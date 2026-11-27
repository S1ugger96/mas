# Домашнее задание к занятию «Микросервисы: масштабирование»

## Задача 1: Кластеризация

Сравнил три варианта:

| Требование | Kubernetes | Docker Swarm | Nomad (+ Consul, Vault) |
|---|---|---|---|
| Поддержка контейнеров | да (containerd, CRI-O) | да (Docker) | да (Docker, Podman, а также VM и бинарники) |
| Обнаружение сервисов и маршрутизация | да (Service + CoreDNS, Ingress / Gateway API) | да (встроенный DNS, routing mesh) | только через Consul |
| Горизонтальное масштабирование | да (`replicas`, `kubectl scale`) | да (`docker service scale`) | да (`count`) |
| Автоматическое масштабирование | да (HPA, VPA, Cluster Autoscaler, KEDA) | нет встроенного | отдельный Nomad Autoscaler |
| Разделение внешних и внутренних ресурсов | да (ClusterIP / NodePort / LoadBalancer, Ingress, NetworkPolicy, Namespaces) | частично (overlay-сети, published ports) | через Consul Connect |
| Переменные среды и секреты | да (ConfigMap, Secret, шифрование в etcd, интеграция с Vault / External Secrets) | да (configs, secrets, только для Swarm services) | через Vault |
| Экосистема и сообщество | стандарт индустрии, managed-версии во всех облаках | развивается слабо | средняя |
| Сложность | высокая | низкая | средняя |

Выбрал **Kubernetes**.

Как в нём закрывается каждое требование:

| Требование | Чем закрывается в Kubernetes |
|---|---|
| Поддержка контейнеров | Pod из одного или нескольких контейнеров, container runtime — containerd |
| Обнаружение сервисов и маршрутизация | Service даёт стабильный IP и DNS-имя (`my-svc.my-namespace.svc.cluster.local`) через CoreDNS, kube-proxy балансирует трафик между подами. Внешняя маршрутизация через Ingress / Gateway API по host и path |
| Горизонтальное масштабирование | Deployment / StatefulSet с параметром `replicas`, `kubectl scale deployment app --replicas=5` |
| Автоматическое масштабирование | HPA меняет число подов по CPU, RAM и кастомным метрикам, Cluster Autoscaler добавляет ноды в кластер, KEDA масштабирует по событиям (например, по длине очереди) |
| Разделение внешних и внутренних ресурсов | Тип Service: `ClusterIP` доступен только внутри кластера, `LoadBalancer` / `NodePort` / Ingress открывают доступ снаружи. NetworkPolicy ограничивает трафик между подами, Namespaces разделяют окружения и команды |
| Переменные среды и секреты | ConfigMap для обычных настроек и Secret для паролей и ключей, передаются в контейнер как переменные среды (`env` / `envFrom`) или файлы. Secret можно шифровать в etcd (encryption at rest), доступ ограничивается через RBAC, есть интеграция с HashiCorp Vault / облачным KMS через External Secrets Operator |

Дополнительно:
- Kubernetes по сути стандарт индустрии, managed-версия есть у всех облачных провайдеров (Yandex Managed Service for Kubernetes, EKS, GKE), control plane там обслуживает провайдер;
- конфигурация описывается декларативно в yaml, хранится в git (GitOps через Argo CD / Flux), деплой через Helm;
- есть самовосстановление: упавшие поды перезапускаются, работают liveness / readiness probes, rolling update и откат.

Docker Swarm проще, но в нём нет автомасштабирования, и он слабо развивается. Nomad закрывает требования только в связке с Consul и Vault, то есть получается три продукта вместо одного.
