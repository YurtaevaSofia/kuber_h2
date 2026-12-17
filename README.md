# Домашнее задание "Сетевое взаимодействие в Kubernetes" - Юртаева Софья Вячеславовна

[Условия задания](https://github.com/netology-code/kuber-homeworks/blob/shkuber-16/1.4/1.4.md)

Проверка выполнена в локальном кластере k3s v1.32.2+k3s1 в Docker. Использованы пространство имён `default` и встроенный Ingress-контроллер Traefik. На компьютере порт 30080 направлен на порт 30080 узла, а 18080 — на порт 80 узла. На скриншотах показан сохранённый вывод команд. Из HTML-ответов nginx оставлена строка с заголовком страницы.

## 1. Доступ через ClusterIP и NodePort

[Deployment multi-container](manifests/deployment-multi-container.yaml) создаёт три реплики. В каждом Pod оба контейнера используют один IP-адрес. Чтобы оба веб-сервера могли запуститься, nginx слушает порт 80, а для multitool задана переменная `HTTP_PORT=8080`.

| Сервис | Порт для запроса | Куда поступает запрос |
| --- | --- | --- |
| [ClusterIP](manifests/service-clusterip.yaml) | 9001 | nginx, порт 80 |
| [ClusterIP](manifests/service-clusterip.yaml) | 9002 | multitool, порт 8080 |
| [NodePort](manifests/service-nodeport.yaml) | 30080 на узле | nginx, порт 80 |

```bash
kubectl apply -f manifests/deployment-multi-container.yaml
kubectl apply -f manifests/service-clusterip.yaml -f manifests/service-nodeport.yaml
kubectl rollout status deployment/multi-container
kubectl get pods -l app=multi-container
kubectl get svc clusterip nodeport
```

Первые два запроса выполняются из отдельного Pod по DNS-имени сервиса. Последний запрос выполняется с компьютера через NodePort.

```bash
kubectl run test-pod --image=wbitt/network-multitool:alpine-extra --restart=Never --command -- sleep 1800
kubectl wait --for=condition=Ready pod/test-pod --timeout=120s
kubectl exec test-pod -- curl -fsS clusterip:9001
kubectl exec test-pod -- curl -fsS clusterip:9002
curl -fsS http://127.0.0.1:30080
kubectl delete pod test-pod
```

![Три Pod с двумя готовыми контейнерами, сервисы и ответы на три запроса](screenshots/services.png)

На портах 9001 и 30080 получена страница Welcome to nginx! На порту 9002 multitool вернул имя и IP-адрес одной из трёх реплик.

## 2. Маршрутизация через Ingress

[Ingress web](manifests/ingress.yaml) выбирает сервис по наиболее длинному совпадающему префиксу пути.

| Путь | Service | Deployment | Образ |
| --- | --- | --- | --- |
| `/` | [frontend](manifests/service-frontend.yaml) | [frontend](manifests/deployment-frontend.yaml) | nginx |
| `/api` | [backend](manifests/service-backend.yaml) | [backend](manifests/deployment-backend.yaml) | wbitt/network-multitool |

При прямом запросе к multitool путь `/api` вернул HTTP 404. В манифест Ingress добавлен Middleware Traefik `strip-api`. После выбора сервиса он удаляет префикс `/api`, и backend получает запрос к своей корневой странице. Путь `/` у frontend остаётся без изменений.

```bash
kubectl -n kube-system rollout status deployment/traefik
kubectl apply -f manifests/deployment-frontend.yaml -f manifests/deployment-backend.yaml
kubectl apply -f manifests/service-frontend.yaml -f manifests/service-backend.yaml
kubectl apply -f manifests/ingress.yaml
kubectl rollout status deployment/frontend
kubectl rollout status deployment/backend
kubectl get deploy frontend backend
kubectl get svc frontend backend
kubectl get ingress web
curl -fsS http://127.0.0.1:18080/
curl -fsS http://127.0.0.1:18080/api
```

![Состояние приложений, сервисы, Ingress и ответы по обоим путям](screenshots/ingress.png)

По пути `/` открылась стартовая страница nginx. По пути `/api` multitool вернул имя Pod `backend-65c6888dd7-42jsv` и его IP-адрес `10.42.0.6`.
