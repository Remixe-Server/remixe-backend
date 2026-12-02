# REMIXE — Backend (Spring Boot + IA Multimodal)

API REST corporativa, autenticação HMAC-SHA256, telemetria de formatos de aprendizagem e motor de geração de PDFs/Áudios/Quizzes com **Gemini 3.8 Flash**.

## Deploy na AWS EC2 (Docker)
```bash
cp .env.ec2.example .env
# Preencha DB_PASSWORD, APP_JWT_SECRET e GEMINI_API_KEY no .env
bash deploy-ec2.sh
```
