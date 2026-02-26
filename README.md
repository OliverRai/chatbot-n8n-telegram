# 🤖 Telegram Weather Bot – n8n + OpenWeather

Este projeto implementa um **chatbot no Telegram utilizando n8n** que informa a **temperatura atual de qualquer cidade do Brasil**.

O bot recebe o nome da cidade e do estado via mensagem, processa e normaliza a entrada, consulta a **API gratuita do OpenWeather** e devolve ao usuário uma **mensagem curta, clara e amigável** com a temperatura atual em **graus Celsius (°C)**.

Caso a cidade não exista ou a entrada seja inválida, o bot retorna uma mensagem de erro orientando o formato correto.

---

## 📌 Funcionalidades

- Integração com Telegram usando **Telegram Trigger**
- Normalização da entrada do usuário:
  - remoção de acentos
  - conversão para letras minúsculas
  - remoção de espaços extras
- Aceita mensagens como:
  - `São Paulo,SP`
  - `sao paulo sp`
  - `trata sao paulo sp`
- Consulta à API do OpenWeather
- Retorno da temperatura em **graus Celsius**
- Tratamento de erro para cidade não encontrada

---

## 🧱 Estrutura do Workflow

### Fluxo do workflow

1. **Telegram Trigger**
   - Inicia o workflow ao receber uma mensagem de texto no Telegram.

2. **Code (JavaScript) – Processamento da entrada**
   - Captura o texto da mensagem
   - Normaliza a string (acentos, espaços e minúsculas)
   - Extrai cidade e UF
   - Monta a variável `queue` no formato aceito pela OpenWeather:
     ```
     cidade,UF,BR
     ```

3. **Set node**
   - Garante explicitamente a existência da variável `queue`, conforme exigido no enunciado.

4. **HTTP Request – OpenWeather**
   - Endpoint utilizado:
     ```
     https://api.openweathermap.org/data/2.5/weather
     ```
   - Parâmetros enviados via query:
     - `q` → valor de `queue`
     - `units` → `metric` (graus Celsius)
     - `lang` → `pt_br`

5. **IF node – Validação da resposta**
   - Verifica se a resposta da API foi bem-sucedida.
   - Direciona o fluxo para sucesso ou erro.

6. **Code (JavaScript) – Mensagem de sucesso**
   - Extrai e arredonda a temperatura
   - Monta a mensagem final amigável, por exemplo:
     ```
     🌤️ A temperatura em Belo Horizonte é de 25°C.
     ```

7. **Telegram Send Message**
   - Envia a resposta ao usuário no Telegram.

8. **Tratamento de erro**
   - Em caso de erro ou cidade inexistente, o bot responde:
     ```
     ❌ Cidade não encontrada. Use o formato Cidade,UF (ex.: São Paulo,SP).
     ```

---

## 🔐 Credenciais Necessárias

⚠️ **Nenhuma credencial ou token está embutido no JSON do workflow**, conforme exigido no enunciado.

### Telegram
1. Criar um bot via **@BotFather**
2. Obter o `TELEGRAM_BOT_TOKEN`
3. Criar uma credencial do tipo **Telegram API** no n8n
4. Associar essa credencial aos nodes do Telegram

### OpenWeather
1. Criar uma conta gratuita em: https://openweathermap.org/
2. Gerar uma **API Key**
3. Criar uma credencial do tipo **OpenWeatherMap API** no n8n
4. Associar essa credencial ao node **HTTP Request**

---

## 📥 Como importar o workflow

1. Acesse a interface do n8n
2. Clique em **Import workflow**
3. Selecione o arquivo:
4. Configure as credenciais:
- Telegram
- OpenWeather
5. Salve e **ative o workflow**

---

## 🧪 Exemplos de uso

### Entrada válida
4. Configure as credenciais:
- Telegram
- OpenWeather
5. Salve e **ative o workflow**

---

## 🧪 Exemplos de uso

### Entrada válida
4. Configure as credenciais:
- Telegram
- OpenWeather
5. Salve e **ative o workflow**

---

## 🧪 Exemplos de uso

### Entrada válida

São Paulo,SP


### Resposta
A temperatura em São Paulo é de 25°C.


---

### Entrada inválida

SaoPaulo



### Resposta
❌ Cidade não encontrada. Use o formato Cidade,UF (ex.: São Paulo,SP).