# Ollama + GLM-4.7-Flash в Docker

Запуск Ollama с моделью **GLM-4.7-Flash** (Q4_K_M) из Hugging Face в Docker.

## Быстрый старт

```bash
cp .env.example .env   # Windows: copy .env.example .env
# Опционально: заполнить OLLAMA_API_KEY, HF_TOKEN в .env
```

### CPU
```bash
docker-compose up -d
```

### NVIDIA GPU
```bash
docker-compose -f docker-compose.yml -f docker-compose.nvidia.yml up -d
```

> **Требование:** [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html)

## Что происходит при запуске

1. **ollama** — основной контейнер с Ollama (порт 11434)
2. **ollama-init** — один раз загружает модель из Hugging Face и завершается

Модель: `hf.co/AaryanK/GLM-4.7-Flash-GGUF:Q4_K_M` (~2.5 GB)

## Использование

### Чат в консоли
```bash
# Список моделей
docker exec -it ollama ollama list

# Запуск чата (имя модели после загрузки — см. ollama list)
docker exec -it ollama ollama run glm4.7-flash
```

### API
```bash
curl http://localhost:11434/api/generate -d '{
  "model": "glm4.7-flash",
  "prompt": "Привет! Расскажи о себе.",
  "stream": false
}'
```

### Ручная загрузка модели
Если init-контейнер не сработал:
```bash
docker exec -it ollama ollama pull hf.co/AaryanK/GLM-4.7-Flash-GGUF:Q4_K_M
```

## Переменные (.env)

| Переменная      | Описание                                      |
|-----------------|-----------------------------------------------|
| OLLAMA_API_KEY  | Ключ ollama.com (приватные/облачные модели)   |
| HF_TOKEN        | Токен Hugging Face (приватные модели)         |
| MODEL_REPO      | Репозиторий на Hugging Face                   |
| MODEL_FILE      | Имя файла (для справки)                       |
| MODEL_QUANT     | Квантизация для `ollama pull`                 |

## Данные

Модели и кэш хранятся в Docker volume `ollama_data`. Для полного сброса:
```bash
docker-compose down -v
```
