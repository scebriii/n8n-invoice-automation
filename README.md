# Sistema de Automatizacion de Facturas — n8n

Workflow que procesa facturas PDF automaticamente usando vision AI y las registra en Google Sheets.

## Que hace

- Detecta PDFs nuevos en carpeta de Google Drive
- Convierte a base64 y envia a Gemini 2.5 Flash para extraccion de datos
- Fallback automatico a Claude (Anthropic) si Gemini falla
- Extrae: fecha, categoria, emisor, descripcion, importe, IVA, total, moneda
- Registra todos los datos en Google Sheets con URL del documento

## Stack

n8n · Google Drive API · Gemini 2.5 Flash · Claude (backup) · Google Sheets

## Setup

1. Importa `workflow.json` en n8n
2. Credenciales: Google Drive OAuth2, Google Sheets OAuth2
3. Añade tus API keys en los nodos HTTP Request:
   - `YOUR_GEMINI_API_KEY` → Google AI Studio
   - `YOUR_ANTHROPIC_API_KEY` → console.anthropic.com
4. Configura la carpeta de Google Drive y la Sheet destino
5. Activa el workflow

## Autor

Sergio Cebrian · github.com/scebriii