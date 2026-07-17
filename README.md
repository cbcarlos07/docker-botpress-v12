Após subir, conecte o Botpress ao Rocket.Chat

Acesse o Botpress em http://localhost:3001
Crie um bot → vá em Configurações → Integrações → Rocket.Chat
Preencha:

```
ROCKETCHAT_URL=http://rocketchat:3000
ROCKETCHAT_USER=botpress_user
ROCKETCHAT_PASSWORD=botpress_pass
```

No Rocket.Chat, crie um usuário com role Bot para o Botpress usar.

Passo a passo
### 1. Suba para o Mongo 7 primeiro:
``` yaml
mongodb:
  image: mongo:7.0
```
``` bash
docker-compose down
docker-compose up -d mongodb
```
### 2. Atualize o featureCompatibilityVersion para 7.0:
``` bash
docker exec -it <container_mongodb> mongosh
```
``` bash
db.adminCommand({ setFeatureCompatibilityVersion: "7.0", confirm: true })
```
### 3. Pare e suba para o Mongo 8:
``` yaml
mongodb:
  image: mongo:8.0
```
``` bash
docker-compose down
docker-compose up -d mongodb
```
### 4. Atualize o featureCompatibilityVersion para 8.0:
``` bash
docker exec -it <container_mongodb> mongosh
```
``` javascript
db.adminCommand({ setFeatureCompatibilityVersion: "8.0", confirm: true })
```
5. Suba tudo:
``` bash
docker-compose up -d
```

### Conectar ao rocket
https://docs.ligerosmart.org/kb/chatbot-integrando-o-botpress-com-o-rocket-chat/