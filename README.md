# CI/CD demo для Kubernetes

Минимальный проект для практической работы: HTTP-приложение, Docker-сборка, публикация образа в GHCR и доставка в Kubernetes через GitHub Actions.

## Что есть в проекте

- `main.go` - HTTP-сервер, обрабатывает `GET /` и `GET /healthz`.
- `Dockerfile` - сборка контейнера с приложением.
- `.github/workflows/cicd.yml` - CI/CD pipeline, запускается при появлении git-тега `v*` или вручную через `workflow_dispatch`.
- `k8s/` - `Namespace`, `Deployment`, `Service`, `Ingress` для Kubernetes.

## Как запустить pipeline

1. Создай GitHub-репозиторий и отправь туда код.

```bash
git init
git add .
git commit -m "Add CI/CD demo app"
git branch -M main
git remote add origin git@github.com:<user>/<repo>.git
git push -u origin main
```

2. Подготовь Kubernetes-кластер с ingress-controller. Для локального `minikube` подойдет:

```bash
minikube addons enable ingress
minikube tunnel
```

3. Добавь в GitHub repository secret `KUBE_CONFIG` со значением kubeconfig:

```bash
kubectl config view --raw
```

4. Добавь GitHub repository variable `APP_DOMAIN` со своим доменом. Для `nip.io` домен должен содержать IP ingress-controller, например:

```text
cicd-demo.<ingress-ip>.nip.io
```

Для `minikube` IP можно узнать так:

```bash
minikube ip
```

Если variable `APP_DOMAIN` не задана, workflow применит домен из `k8s/ingress.yaml`.

5. Если ingress-class в твоем кластере называется не `nginx`, добавь GitHub repository variable `INGRESS_CLASS` с нужным названием.

6. Если образ в GHCR приватный, сделай package публичным или создай в Kubernetes `imagePullSecret` для `ghcr.io`.

7. Поменяй домен в `k8s/ingress.yaml`, если хочешь деплоить манифесты вручную без `APP_DOMAIN`. Сейчас указан локальный вариант:

```text
cicd-demo.127.0.0.1.nip.io
```

8. Запусти сборку и деплой тегом:

```bash
git tag v1.0.0
git push origin v1.0.0
```

## Проверка

После успешного workflow приложение должно быть доступно по HTTP. Используй домен из `APP_DOMAIN` или из `k8s/ingress.yaml`:

```bash
curl http://<your-domain>/
curl http://<your-domain>/healthz
```

Также можно проверить ресурсы в кластере:

```bash
kubectl -n cicd-demo get pods,svc,ingress
```
