# O Futuro à Prova de Falhas: Construindo uma Arquitetura AWS do Zero à Escala
**REC'n'Play - 13/11/2026**

### Direitos Autorais e Condições de Uso
Este material é protegido pela Lei de Direitos Autorais (Lei nº 9.610/98). Ao ter acesso a este conteúdo, você concorda que:
* O uso é exclusivo para fins educacionais e pessoais.
* É proibido: copiar, reproduzir, distribuir, comercializar, exibir publicamente ou modificar o conteúdo, seja total ou parcialmente.
* O uso comercial é estritamente vedado.

### Responsabilidade
A violação destas regras é considerada infração de direitos autorais. O compartilhamento não autorizado pode resultar em sanções civis e penais cabíveis, incluindo a cobrança de indenizações.

---

## 📌 Resumo do Laboratório

Neste laboratório prático, você construirá uma **arquitetura em 3 camadas (3-Tier)** resiliente e altamente disponível na AWS. Utilizaremos o Amazon EC2 para computação, o Application Load Balancer para distribuição de tráfego, o Amazon SQS para mensageria e o Amazon DynamoDB como banco de dados NoSQL.

Na **Parte 01**, o foco principal será o **desacoplamento** da aplicação: usar uma fila do SQS entre o Frontend e o Backend garante que picos de acesso ou falhas no processamento não afetem a experiência do usuário. 

Na **Parte 02**, elevaremos o nível da arquitetura solucionando problemas de segurança e escalabilidade: removeremos variáveis sensíveis do código (usando SSM Parameter Store), implementaremos Auto Scaling Groups (para recuperação automática de falhas), adicionaremos cache global (CloudFront).

## 📋 Requisitos
* Conta ativa na AWS.
* Navegador web atualizado (recomendamos Firefox ou Chrome).
* Privilégios no IAM para criação e gerenciamento de EC2, ELB, SQS, DynamoDB, SSM e Roles.
* Editor de texto simples (Bloco de Notas, VSCode, etc.) para manipular os scripts.
* Uma **VPC já criada** contendo: 2 sub-redes públicas e 4 sub-redes privadas (distribuídas em 2 Zonas de Disponibilidade), além de Internet Gateway e NAT Gateway configurados.

## 🎯 Objetivos
**Parte 01: Fundação e Desacoplamento**
* Provisionar uma tabela no **DynamoDB** para armazenamento definitivo de requisições.
* Criar uma fila no **Amazon SQS** para receber requisições do Frontend de forma assíncrona.
* Configurar **Security Groups** (Grupos de Segurança) entre o Load Balancer e as instâncias EC2.
* Criar uma **IAM Role** (Função) permitindo comunicação segura (sem uso de chaves fixas).
* Implantar instâncias **EC2** para o Frontend sob um **Application Load Balancer**.
* Implantar instâncias **EC2** para o Backend para processar as mensagens da fila.

**Parte 02: Escalabilidade e Segurança**
* Criar parâmetros centralizados no **AWS Systems Manager Parameter Store**.
* Habilitar acesso remoto seguro às instâncias via **Session Manager** (sem abrir porta SSH).
* Criar Launch Templates e configurar **Auto Scaling Groups** para as camadas de frontend e backend.
* Criar uma distribuição do **Amazon CloudFront** para aceleração de conteúdo.


---

# PARTE 01: Construindo a Fundação
---
## Arquiteturas

### Arquitetura Atual
![Fase 01](https://hackmd.io/_uploads/ByUjXeNAfe.png)

### Arquitetura Fase 01
**Modelo estrutural expandido e de escopo total**
![Fase 02](https://hackmd.io/_uploads/SJ4TSe4RMg.png)

**Modelo estrutural Simples**
![Fase 02 Simples](https://hackmd.io/_uploads/HyTYuxV0Mg.png)

---
### 1. Acesso ao Ambiente
1. Acesse o **Console de Gerenciamento da AWS**.
> ***Atenção**
> A interface do Console de Gerenciamento da AWS pode sofrer pequenas alterações visuais ao longo do tempo, mas os conceitos e a localização geral dos serviços  permanecem consistentes.*
2. Verifique no canto superior direito se você está na região correta (**`us-east-1`**) e na conta do laboratório para evitar cobranças indevidas.
---
### 2. Criação da Tabela no DynamoDB (Banco de Dados)
Iniciaremos pela camada de dados, pois precisaremos do nome da tabela para as configurações subsequentes.
1. Na barra de pesquisa do console, digite **DynamoDB** e acesse o serviço.
2. No menu esquerdo, clique em **Tabelas** e depois no botão laranja **Criar tabela**.
3. **Nome da tabela:** `recnplay-tabela-registros-<seu-nome-e-sobrenome>` *(Anote este nome, usaremos nos scripts!)*.
4. **Chave de partição:** `requestId` (Tipo: **String**).
![image](https://hackmd.io/_uploads/B1OiR-eAze.png)
5. Mantenha as demais configurações no padrão e clique em **Criar tabela**. (O provisionamento pode levar alguns instantes). 
---
### 3. Criação da Fila no Amazon SQS (Mensageria)
O SQS fará o "meio de campo" absorvendo as requisições do Frontend e entregando aos Workers do Backend.
1. Na barra de pesquisa, digite **SQS** e acesse o serviço.
2. Clique em **Filas** no menu esquerdo e depois em **Criar fila**.
3. **Tipo:** Padrão (Standard).
4. **Nome da fila:** `recnplay-fila-registros-<seu-nome-e-sobrenome>`.
![image](https://hackmd.io/_uploads/BkWmkMx0Ml.png)
5. Mantenha as demais configurações e clique em **Criar fila**.
6. Após a criação, na aba de Detalhes, **copie a URL da fila** e guarde em seu bloco de notas, usaremos nos scripts.
![image](https://hackmd.io/_uploads/Sk6srGxRMl.png)
---
### 4. Configuração dos Security Groups
1. Acesse o serviço **EC2**.
2. No menu esquerdo, sob "Rede e Segurança", clique em **Security groups**.
3. **Criando o SG do Load Balancer:**
   * Clique em **Criar grupo de segurança**.
   * **Nome:** `recnplay-loadbalancer-sg-<seu-nome>`
   * **Descrição:** Grupo de seguranca para o ALB
   * **VPC:** Selecione a sua VPC `recnplay-vpc` (Não use a default).
![image](https://hackmd.io/_uploads/BytElGgAfe.png)
   * **Regras de entrada:** Adicione uma regra do tipo **HTTP**, origem **0.0.0.0/0** (Isso permite acesso da internet ao Load Balancer).
![image](https://hackmd.io/_uploads/HkU8gflCze.png)
   * Clique em **Criar grupo de segurança**.
4. **Criando o SG das Instâncias EC2:**
   * Clique novamente em **Criar grupo de segurança**.
   * **Nome:** `recnplay-ec2-sg-<seu-nome>`
   * **Descrição:** Grupo de seguranca para as EC2
   * **VPC:** Selecione a VPC `recnplay-vpc`.  (Não use a default).
![image](https://hackmd.io/_uploads/SJmZbMgRGe.png)
   * **Regras de entrada:** Adicione uma regra do tipo **HTTP**, origem **Personalizado**, e selecione o ID do grupo de segurança do ALB criado no passo anterior (`recnplay-loadbalancer-sg-...`). *Isso garante que as EC2 só receberão tráfego vindo exclusivamente do Load Balancer.*
![image](https://hackmd.io/_uploads/H1qJWzeAfe.png)
   * Clique em **Criar grupo de segurança**.
---
### 5. Criação da IAM Role (Permissões de Acesso)
As instâncias precisarão de permissões dinâmicas para acessar outros serviços AWS, sem precisarmos expor chaves de acesso no código.
1. Acesse o serviço **IAM**. Vá em **Funções** (Roles) e clique em **Criar função**.
2. **Entidade confiável:** Serviço da AWS.
3. **Caso de uso:** EC2. Clique em Próximo.
![image](https://hackmd.io/_uploads/BJXfUzg0Gl.png)
4. **Adicionar permissões:** Pesquise e marque:
   * `AmazonDynamoDBFullAccess`
   * `AmazonSQSFullAccess`
   * `AmazonS3ReadOnlyAccess` *(Necessário para o script baixar as logos do REC'n'Play do bucket S3)*.
5. Clique em Próximo.
6. **Nome da função:** `recnplay-ec2-role-<seu-nome-e-sobrenome>`.
![image](https://hackmd.io/_uploads/B1P1SGe0fg.png)
![image](https://hackmd.io/_uploads/BkUeHflCGe.png)
7. . Clique em **Criar função**.
---
### 6. Subindo o Frontend (Camada Web)

#### Instância Frontend 1
1. No serviço **EC2**, clique em **Instâncias** e depois em **Executar instâncias**.
2. **Nome:** `recnplay-frontend1-<seu-nome>`
3. **AMI:** Amazon Linux 2023.
4. **Tipo de instância:** `t2.micro`.
5. **Par de chaves:** Prosseguir sem um par de chaves (não recomendado para produção, mas ideal para este laboratório).
6. **Configurações de rede (Editar):**
   * **VPC:** Selecione a sua VPC `recnplay-vpc` (Não use a default).
   * **Sub-rede:** Selecione a `recnplay-vpc-subnet-private-001`.
   * **Atribuir IP público:** Desabilitar (Privilégio mínimo: as EC2 ficam privadas, só o ALB será público).
   * **Firewall:** Selecionar grupo existente -> `recnplay-ec2-sg-<seu-nome>`.
![image](https://hackmd.io/_uploads/H1Ns8zxRGe.png)
7. **Detalhes avançados:**
   * **Perfil de instância do IAM:** Selecione a `recnplay-ec2-role-<seu-nome>` criada anteriormente.
![image](https://hackmd.io/_uploads/rkI0LGlRMg.png)
   * **Dados do usuário (User Data):** Copie o código abaixo para um bloco de notas. **Atenção:** Altere a `SQS_QUEUE_URL`  e o `DYNAMODB_TABLE` no topo do script com os dados que você anotou!

**Código do frontend_parte01.sh:**

```bash
#!/bin/bash
set -e

# =====================================================================
# CONFIGURAÇÕES PRINCIPAIS (Preencha com os seus dados da AWS)
# =====================================================================
SQS_QUEUE_URL="COLOQUE_A_URL_DA_SUA_FILA_AQUI"
DYNAMODB_TABLE="COLOQUE_O_NOME_DA_SUA_TABELA_AQUI"
# =====================================================================

yum update -y --security
yum install -y python3 python3-pip unzip
pip3 install flask boto3 requests

TOKEN=$(curl -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
PRIVATE_IP=$(curl -H "X-aws-ec2-metadata-token: $TOKEN" -s http://169.254.169.254/latest/meta-data/local-ipv4)
INSTANCE_ID=$(curl -H "X-aws-ec2-metadata-token: $TOKEN" -s http://169.254.169.254/latest/meta-data/instance-id)
REGION=$(curl -H "X-aws-ec2-metadata-token: $TOKEN" -s http://169.254.169.254/latest/meta-data/placement/region)
ACCOUNT_ID=$(curl -H "X-aws-ec2-metadata-token: $TOKEN" -s http://169.254.169.254/latest/dynamic/instance-identity/document | grep accountId | awk -F\" '{print $4}')
USER_ID=$(curl -H "X-aws-ec2-metadata-token: $TOKEN" -s -f http://169.254.169.254/latest/meta-data/iam/security-credentials/ || echo "Nenhuma IAM Role")

mkdir -p /opt/frontend-app

# Baixa o ficheiro do S3 e descompacta
aws s3 cp s3://recnplay-workshop-aws-2026/logos.zip /opt/frontend-app/logos.zip
unzip -j /opt/frontend-app/logos.zip -d /opt/frontend-app/
rm -f /opt/frontend-app/logos.zip

# =====================================================================
# 1. CRIAR O FICHEIRO HTML SEPARADO
# =====================================================================
cat > /opt/frontend-app/index.html << 'EOF_HTML'
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>REC'n'Play - Workshop AWS</title>
    <link rel="icon" href="{{ url_for('static', filename='recnplay.ico') }}" type="image/x-icon">
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; }
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background: linear-gradient(to bottom, #e2e2e2 0%, #4f4f4f 100%); display: flex; justify-content: center; align-items: center; min-height: 100vh; color: #333; padding: 20px; }
        .card { background-color: #ffffff; padding: 40px; border-radius: 12px; box-shadow: 0 8px 16px rgba(0,0,0,0.1); text-align: center; max-width: 900px; width: 90%; position: relative; }
        h1 { color: #2c3e50; margin-bottom: 5px; font-size: 2.5em; }
        h3 { color: #2c3e50; margin-bottom: 20px; font-size: 1.3em; text-transform: uppercase; }
        .subtitle { font-size: 1.4em; color: #e74c3c; font-style: italic; font-weight: 600; margin-bottom: 15px; }
        p { font-size: 1.2em; color: #555; line-height: 1.5; margin-bottom: 30px; }
        .info-box { background-color: #f8f9fa; border-left: 5px solid #3498db; padding: 20px; border-radius: 4px; text-align: left; font-size: 1.1em; margin-bottom: 30px; display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
        .info-box .full-width { grid-column: span 2; }
        .info-box span { font-weight: bold; color: #e74c3c; word-break: break-all; }
        .form-section { margin-bottom: 30px; display: flex; flex-direction: column; align-items: center; gap: 15px; }
        .input-group { display: flex; width: 100%; gap: 10px; justify-content: center; }
        input[type="text"] { width: 60%; padding: 12px; border: 1px solid #ccc; border-radius: 6px; font-size: 1em; outline: none; transition: border-color 0.3s; }
        input[type="text"]:focus { border-color: #3498db; }
        button { padding: 12px 24px; background-color: #3498db; color: #fff; border: none; border-radius: 6px; font-size: 1em; font-weight: bold; cursor: pointer; transition: background-color 0.3s, transform 0.1s; }
        button:hover { background-color: #2980b9; }
        button:active { transform: scale(0.98); }
        button:disabled { background-color: #95a5a6; cursor: not-allowed; }
        .btn-secondary { background-color: #7f8c8d; padding: 10px 20px; font-size: 0.9em; margin-top: -5px; }
        .btn-secondary:hover { background-color: #636e72; }
        #status-msg { font-size: 0.95em; font-weight: 600; min-height: 20px; }
        .sponsors-section { border-top: 1px solid #eaeaea; padding-top: 20px; margin-top: 10px; }
        .sponsors-title { font-size: 0.9em; color: #888; margin-bottom: 20px; text-transform: uppercase; letter-spacing: 1px; }
        .sponsors-logos { display: flex; justify-content: center; align-items: center; gap: 40px; flex-wrap: wrap; }
        .sponsors-logos img { width: 120px; height: 120px; border-radius: 50%; object-fit: cover; box-shadow: 0 4px 8px rgba(0,0,0,0.15); background-color: #fff; transition: transform 0.2s; }
        .sponsors-logos img:hover { transform: scale(1.05); }
        .modal-overlay { display: none; position: fixed; z-index: 1000; left: 0; top: 0; width: 100%; height: 100%; background-color: rgba(0,0,0,0.7); justify-content: center; align-items: center; backdrop-filter: blur(3px); }
        .modal-content { background-color: #fff; width: 90%; max-width: 600px; border-radius: 12px; padding: 30px; position: relative; box-shadow: 0 15px 30px rgba(0,0,0,0.3); display: flex; flex-direction: column; max-height: 80vh; }
        .close-btn { position: absolute; top: 15px; right: 20px; color: #aaa; font-size: 28px; font-weight: bold; cursor: pointer; transition: color 0.3s; }
        .close-btn:hover { color: #e74c3c; }
        .modal-content h2 { color: #2c3e50; margin-bottom: 20px; border-bottom: 2px solid #eaeaea; padding-bottom: 10px; text-align: left; }
        .mensagens-lista { overflow-y: auto; text-align: left; padding-right: 10px; }
        .msg-item { background-color: #f8f9fa; border-left: 4px solid #e74c3c; padding: 15px; border-radius: 4px; margin-bottom: 15px; box-shadow: 0 2px 4px rgba(0,0,0,0.05); }
        .msg-item .msg-meta { font-size: 0.85em; color: #7f8c8d; margin-bottom: 8px; display: block; }
        .msg-item .msg-texto { font-size: 1.05em; color: #333; }
        
        .footer-credit { margin-top: 30px; padding-top: 15px; border-top: 1px solid #eaeaea; font-size: 0.9em; color: #777; display: flex; justify-content: center; align-items: center; gap: 8px; }
        .footer-credit a { display: flex; align-items: center; text-decoration: none; color: #0077b5; font-weight: bold; transition: transform 0.2s; }
        .footer-credit a:hover { transform: scale(1.1); }
    </style>
</head>
<body>
    <div class="card">
        <h1>Bem Vindos ao REC'n'Play</h1>
        <div class="subtitle">“O Futuro Nasce Aqui”</div>
        <h3>Workshop AWS - Arquitetura Resiliente</h3>
        <p>Parabéns, FrontEnd criado com sucesso. Seguem informações da VM:</p>
        <div class="info-box">
            <div>VM Name: <span id="vm-id">X_INSTANCE_IDX</span></div>
            <div>IP Private: <span>X_PRIVATE_IPX</span></div>
            <div>Region: <span>X_REGIONX</span></div>
            <div>Account ID: <span>X_ACCOUNT_IDX</span></div>
            <div class="full-width">User ID (IAM): <span>X_USER_IDX</span></div>
        </div>
        <div class="form-section">
            <div class="input-group">
                <input type="text" id="mensagem" placeholder="Digite uma mensagem para o DynamoDB...">
                <button id="btn-enviar" onclick="enviarMensagem()">Enviar Mensagem</button>
            </div>
            <button class="btn-secondary" onclick="abrirModal()">Ver Mensagens do DynamoDB</button>
            <div id="status-msg"></div>
        </div>
        <div class="sponsors-section">
            <div class="sponsors-title">Apoiadores</div>
            <div class="sponsors-logos">
                <a href="https://recnplay.pe" target="_blank"><img src="recnplay.png" alt="REC'n'Play"></a>
                <a href="https://aws.amazon.com/pt/" target="_blank"><img src="aws.png" alt="AWS"></a>
                <a href="https://www.pe.senac.br/" target="_blank"><img src="senac.png" alt="Senac"></a>
                <a href="https://escoladanuvem.org/" target="_blank"><img src="edn.png" alt="Escola da Nuvem"></a>
				<a href="https://aircompany.ai/pt/home/" target="_blank"><img src="air.png" alt="Ai/R Company"></a>
            </div>
        </div>
        
        <div class="footer-credit">
            Aplicação desenvolvida por: <b>Generino Bezerra</b>
            <a href="https://www.linkedin.com/in/generinobezerra/" target="_blank">
                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" fill="currentColor" viewBox="0 0 16 16"><path d="M0 1.146C0 .513.526 0 1.175 0h13.65C15.474 0 16 .513 16 1.146v13.708c0 .633-.526 1.146-1.175 1.146H1.175C.526 16 0 15.487 0 14.854zm4.943 12.248V6.169H2.542v7.225zm-1.2-8.212c.837 0 1.358-.554 1.358-1.248-.015-.709-.52-1.248-1.342-1.248S1.2 3.226 1.2 3.934c0 .694.521 1.248 1.327 1.248zm4.908 8.212V9.359c0-.216.016-.432.08-.586.173-.431.568-.878 1.232-.878.869 0 1.216.662 1.216 1.634v3.865h2.401V9.25c0-2.22-1.184-3.252-2.764-3.252-1.274 0-1.845.7-2.165 1.193v.025h-.016l.016-.025V6.169h-2.4c.03.678 0 7.225 0 7.225z"/></svg>
            </a>
        </div>
    </div>
    
    <div id="modal-historico" class="modal-overlay">
        <div class="modal-content">
            <span class="close-btn" onclick="fecharModal()">&times;</span>
            <h2>Histórico de Mensagens</h2>
            <div id="mensagens-lista" class="mensagens-lista"></div>
        </div>
    </div>

    <script>
        function enviarMensagem() {
            const inputMensagem = document.getElementById('mensagem');
            const btnEnviar = document.getElementById('btn-enviar');
            const statusMsg = document.getElementById('status-msg');
            const vmId = document.getElementById('vm-id').innerText;
            const texto = inputMensagem.value.trim();

            if (!texto) { statusMsg.style.color = '#e74c3c'; statusMsg.innerText = 'Digite uma mensagem antes de enviar.'; return; }
            inputMensagem.disabled = true; btnEnviar.disabled = true; btnEnviar.innerText = 'Enviando...'; statusMsg.innerText = '';

            const payload = { vm_origem: vmId, mensagem: texto, timestamp: new Date().toISOString() };

            fetch('/submit', {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(payload)
            })
            .then(res => res.json())
            .then(data => {
                statusMsg.style.color = '#27ae60';
                statusMsg.innerText = 'Mensagem enviada com sucesso!';
                inputMensagem.value = '';
            })
            .catch(err => {
                statusMsg.style.color = '#e74c3c';
                statusMsg.innerText = 'Erro ao enviar a mensagem.';
                console.error(err);
            })
            .finally(() => {
                inputMensagem.disabled = false; btnEnviar.disabled = false; btnEnviar.innerText = 'Enviar Mensagem';
            });
        }
        
        function abrirModal() { document.getElementById('modal-historico').style.display = 'flex'; carregarMensagens(); }
        function fecharModal() { document.getElementById('modal-historico').style.display = 'none'; }

        function carregarMensagens() {
            const lista = document.getElementById('mensagens-lista');
            lista.innerHTML = '<p style="text-align:center; color:#888;">Buscando dados no DynamoDB...</p>';

            fetch('/messages')
            .then(res => res.json())
            .then(data => renderizarMensagens(data))
            .catch(err => {
                lista.innerHTML = '<p style="color:#e74c3c; text-align:center;">Erro ao carregar mensagens.</p>';
            });
        }

        function renderizarMensagens(mensagens) {
            const lista = document.getElementById('mensagens-lista');
            if (!mensagens || mensagens.length === 0) { lista.innerHTML = '<p style="text-align:center;">Nenhuma mensagem processada ainda.</p>'; return; }
            lista.innerHTML = mensagens.map(msg => {
                const dataFormatada = new Date(msg.processed_at || msg.frontend_timestamp || new Date()).toLocaleString('pt-BR');
                return `<div class="msg-item"><span class="msg-meta">🖥️ <b>VM:</b> ${msg.vm_origem || 'Desconhecida'} &nbsp;|&nbsp; 🕒 <b>Data:</b> ${dataFormatada}</span><div class="msg-texto">${msg.mensagem}</div></div>`;
            }).join('');
        }
    </script>
</body>
</html>
EOF_HTML

# =====================================================================
# 2. CRIAR O APP PYTHON
# =====================================================================
cat > /opt/frontend-app/app.py << 'EOF_PYTHON'
import os, json, boto3, uuid
from datetime import datetime, timezone
from flask import Flask, request, jsonify, render_template_string, url_for

app = Flask(__name__, static_folder='.', static_url_path='')

REGION = os.environ.get('AWS_REGION')
QUEUE_URL = os.environ.get('QUEUE_URL')
TABLE_NAME = os.environ.get('TABLE_NAME')

sqs_client = boto3.client('sqs', region_name=REGION)
dynamodb = boto3.resource('dynamodb', region_name=REGION)
table = dynamodb.Table(TABLE_NAME)

# Lê o ficheiro HTML guardado localmente
with open('/opt/frontend-app/index.html', 'r', encoding='utf-8') as f:
    HTML_TEMPLATE = f.read()

@app.route('/')
def index():
    html = HTML_TEMPLATE.replace('X_INSTANCE_IDX', os.environ.get('VM_INSTANCE_ID', 'Desconhecido')) \
                        .replace('X_PRIVATE_IPX', os.environ.get('VM_PRIVATE_IP', 'Desconhecido')) \
                        .replace('X_REGIONX', os.environ.get('AWS_REGION', 'Desconhecida')) \
                        .replace('X_ACCOUNT_IDX', os.environ.get('VM_ACCOUNT_ID', 'Desconhecida')) \
                        .replace('X_USER_IDX', os.environ.get('VM_USER_ID', 'Desconhecido'))
    return render_template_string(html)

@app.route('/submit', methods=['POST'])
def submit():
    try:
        data = request.json
        data['requestId'] = str(uuid.uuid4())
        sqs_client.send_message(QueueUrl=QUEUE_URL, MessageBody=json.dumps(data))
        return jsonify({"status": "success"})
    except Exception as e:
        return jsonify({"status": "error", "message": str(e)}), 500

@app.route('/messages', methods=['GET'])
def get_messages():
    try:
        response = table.scan(Limit=50)
        items = response.get('Items', [])
        items.sort(key=lambda x: x.get('processed_at', ''), reverse=True)
        return jsonify(items)
    except Exception as e:
        return jsonify({"error": str(e)}), 500

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=80)
EOF_PYTHON

cat > /etc/systemd/system/frontend-app.service << EOF_SERVICE
[Unit]
Description=Frontend Web Application - REC'n'Play
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/opt/frontend-app
Environment="AWS_REGION=${REGION}"
Environment="QUEUE_URL=${SQS_QUEUE_URL}"
Environment="TABLE_NAME=${DYNAMODB_TABLE}"
Environment="VM_INSTANCE_ID=${INSTANCE_ID}"
Environment="VM_PRIVATE_IP=${PRIVATE_IP}"
Environment="VM_ACCOUNT_ID=${ACCOUNT_ID}"
Environment="VM_USER_ID=${USER_ID}"
ExecStart=/usr/bin/python3 /opt/frontend-app/app.py
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF_SERVICE

systemctl daemon-reload
systemctl enable frontend-app.service
systemctl restart frontend-app.service
```
8. Cole o script alterado no campo **Dados do usuário (User Data)**.
![image](https://hackmd.io/_uploads/Hkb4pMxCGg.png)
9. Revise as configurações e clique em **Executar instância**.

#### Instância Frontend 2
1. Volte em **Instâncias** e clique em **Executar Instâncias**.
2. **Nome:** `recnplay-frontend2-<seu-nome>`
3. **AMI:** Amazon Linux 2023.
4. **Tipo de instância:** `t2.micro`.
5. **Par de chaves:** Prosseguir sem um par de chaves (não recomendado para produção, mas ideal para este laboratório).
6. **Configurações de rede (Editar):**
   * **VPC:** Selecione a sua VPC `recnplay-vpc` (Não use a default).
   * **Sub-rede:** Selecione a `recnplay-vpc-subnet-private-002` (Isso garante que ela fique em uma Zona de Disponibilidade diferente da primeira, implementando a tolerância a falhas).
   * **Atribuir IP público:** Desabilitar (Privilégio mínimo: as EC2 ficam privadas, só o ALB será público).
   * **Firewall:** Selecionar grupo existente -> `recnplay-ec2-sg-<seu-nome>`.
![image](https://hackmd.io/_uploads/HJC0PzgRMl.png)
7. **Detalhes avançados:**
   * **Perfil de instância do IAM:** Selecione a `recnplay-ec2-role-<seu-nome>` criada anteriormente.
   * No campo **Dados do usuário**, cole *exatamente* o mesmo script que você acabou de utilizar e editar para o Frontend 1.
8. Revise as configurações e clique em **Executar instância**.
---
### 7. Balanceamento de Carga
#### Criando o Target Group (Grupo de Destino)
1. No EC2, vá em Balanceamento de carga e clique em **Grupos de destino**.
2. Clique em **Criar grupo de destino**.
   * **Tipo:** Instâncias
   * **Nome:** `recnplay-tg-front-<seu-nome>`
   * **Protocolo:** HTTP | **Porta:** 80
![image](https://hackmd.io/_uploads/H1T_KMeRfl.png)
   * **VPC:** Selecione a sua VPC `recnplay-vpc` (Não use a default).
![image](https://hackmd.io/_uploads/S1mOdfxCfg.png)
3. Em Configurações avançadas de verificação de integridade (Health Checks), mude o **Intervalo** para 10 segundos.
![image](https://hackmd.io/_uploads/H1g6OMgAfe.png)
![image](https://hackmd.io/_uploads/HyjktzgRMx.png)
4. Clique em Próximo.
5. Selecione as duas instâncias `frontend1` e `frontend2` criadas.
![image](https://hackmd.io/_uploads/ryPpYzgRGg.png)
6. Clique em **Incluir como pendente abaixo**.
![image](https://hackmd.io/_uploads/Hkoe9fg0Gg.png)
7. Revise as configurações e depois em **Criar grupo de destino**.

#### Criando o Application Load Balancer
1. Acesse **Load balancers** no menu e clique em **Criar load balancer** (Escolha Application Load Balancer).
2. **Nome:** `recnplay-alb-<seu-nome>`
3. **Esquema:** Voltado para a Internet (Internet-facing)
![image](https://hackmd.io/_uploads/B1VOcMgRMe.png)
4. **Rede:** Selecione a VPC do projeto e marque as DUAS sub-redes PÚBLICAS (`recnplay-vpc-subnet-public-001` e `recnplay-vpc-subnet-public-002`).
![image](https://hackmd.io/_uploads/HyFj9MgRGe.png)
5. **Grupos de segurança:** Selecione o `recnplay-loadbalancer-sg-<seu-nome>`.
![image](https://hackmd.io/_uploads/SJaysMlAMl.png)
6. **Listeners e roteamento:** Em Ação padrão, encaminhe para o `recnplay-tg-front-<seu-nome>`.
![image](https://hackmd.io/_uploads/rJ0EsMx0Me.png)
7. Clique em **Criar load balancer**.
8. **Copie o Nome do DNS** do Load Balancer (Ex: *recnplay-alb-xxxx.us-east-1.elb.amazonaws.com*). O provisionamento leva de 2 a 3 minutos.
![image](https://hackmd.io/_uploads/Bkr_jMxCfx.png)
---
### 8. Subindo o Backend (Camada de Processamento)

Os Workers consumirão a fila de forma robusta e persistirão os dados.

#### Instâncias Backend 1
1. Volte em **Instâncias** e clique em **Executar Instâncias**.
2. **Nome:** `recnplay-backend1-<seu-nome>`
3. **AMI:** Amazon Linux 2023 | **Tipo:** `t2.micro`
4. **Par de chaves:** Prosseguir sem par de chaves.
5. **Configurações de rede:**
   * **VPC:** Selecione a sua VPC `recnplay-vpc` (Não use a default).
   * **Sub-rede:** `recnplay-vpc-subnet-private-003` (Rede isolada para backend).
   * **Atribuir IP público:** Desabilitar.
   * **Firewall:** Selecione o `recnplay-ec2-sg-<seu-nome>`.
![image](https://hackmd.io/_uploads/S1qSnflCGe.png)
6. **Detalhes avançados:**
   * **Perfil do IAM:** Selecione a `recnplay-ec2-role-<seu-nome>`.
![image](https://hackmd.io/_uploads/SyhvnGeRzl.png)
   * **Dados do usuário (User Data):** Copie o código abaixo para um bloco de notas. **Atenção:** Altere a `SQS_QUEUE_URL` e a `DYNAMODB_TABLE` no topo do script com os dados que você anotou!

**Código do backend_parte01.sh:**

```bash
#!/bin/bash
set -e

# =====================================================================
# 1. CONFIGURAÇÕES PRINCIPAIS (Preencha com os seus dados da AWS)
# =====================================================================
SQS_QUEUE_URL="COLOQUE_A_URL_DA_SUA_FILA_AQUI"
DYNAMODB_TABLE="COLOQUE_O_NOME_DA_SUA_TABELA_AQUI"
# =====================================================================

yum update -y --security
yum install -y python3 python3-pip
pip3 install flask boto3 requests

TOKEN=$(curl -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
AWS_REGION=$(curl -H "X-aws-ec2-metadata-token: $TOKEN" -s http://169.254.169.254/latest/meta-data/placement/region)

mkdir -p /opt/backend-worker

cat > /opt/backend-worker/worker.py << 'EOF'
import boto3
import json
import time
import logging
import uuid
import os
from datetime import datetime, timezone
from botocore.exceptions import ClientError

logging.basicConfig(level=logging.INFO, format='%(asctime)s - %(levelname)s - %(message)s')
logger = logging.getLogger(__name__)

QUEUE_URL = os.environ.get('QUEUE_URL')
TABLE_NAME = os.environ.get('TABLE_NAME')
REGION_NAME = os.environ.get('AWS_REGION')

sqs = boto3.client('sqs', region_name=REGION_NAME)
dynamodb = boto3.resource('dynamodb', region_name=REGION_NAME)
table = dynamodb.Table(TABLE_NAME)

def process_message(message_body):
    try:
        item = {
            'requestId': message_body.get('requestId') or str(uuid.uuid4()), 
            'vm_origem': message_body.get('vm_origem', 'Desconhecida'),
            'mensagem': message_body.get('mensagem', ''),
            'frontend_timestamp': message_body.get('timestamp', ''),
            'processed_at': datetime.now(timezone.utc).isoformat(),
            'status': 'processed'
        }
        table.put_item(Item=item)
        logger.info(f"Sucesso: Mensagem salva com requestId {item['requestId']}")
        
    except ClientError as e:
        logger.error(f"Erro no DynamoDB: {e.response['Error']['Message']}")
        raise
    except Exception as e:
        logger.error(f"Erro inesperado: {str(e)}")
        raise

def poll_queue():
    logger.info(f"Worker iniciado. Fila: {QUEUE_URL}")
    while True:
        try:
            response = sqs.receive_message(
                QueueUrl=QUEUE_URL, MaxNumberOfMessages=10, WaitTimeSeconds=20, VisibilityTimeout=30
            )
            messages = response.get('Messages', [])
            if not messages:
                continue
                
            for message in messages:
                try:
                    message_body = json.loads(message['Body'])
                    process_message(message_body)
                    sqs.delete_message(QueueUrl=QUEUE_URL, ReceiptHandle=message['ReceiptHandle'])
                except json.JSONDecodeError:
                    sqs.delete_message(QueueUrl=QUEUE_URL, ReceiptHandle=message['ReceiptHandle'])
                except Exception as e:
                    logger.warning(f"Falha na mensagem {message['MessageId']}")
                    
        except Exception as e:
            time.sleep(5)

if __name__ == '__main__':
    poll_queue()
EOF

cat > /etc/systemd/system/backend-worker.service << EOF
[Unit]
Description=Backend Worker Service - REC'n'Play
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/opt/backend-worker																										  
Environment="PYTHONUNBUFFERED=1"
Environment="AWS_REGION=${AWS_REGION}"
Environment="QUEUE_URL=${SQS_QUEUE_URL}"
Environment="TABLE_NAME=${DYNAMODB_TABLE}"
ExecStart=/usr/bin/python3 /opt/backend-worker/worker.py
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable backend-worker.service
systemctl restart backend-worker.service
```
7. Cole o script alterado no campo **Dados do usuário (User Data)**.
![image](https://hackmd.io/_uploads/rkqohMxRfl.png)
8. Revise as configurações e clique em **Executar instância**.

#### Instância Backend 2
1. Volte em **Instâncias** e clique em **Executar Instâncias**.
2. **Nome:** `recnplay-backend2-<seu-nome>`
3. **AMI:** Amazon Linux 2023 | **Tipo:** `t2.micro`
4. **Par de chaves:** Prosseguir sem par de chaves.
5. **Configurações de rede:**
   * **VPC:** Selecione a sua VPC `recnplay-vpc` (Não use a default).
   * **Sub-rede:** `recnplay-vpc-subnet-private-004` (Rede isolada para backend).
   * **Atribuir IP público:** Desabilitar.
   * **Firewall:** Selecione o `recnplay-ec2-sg-<seu-nome>`.
![image](https://hackmd.io/_uploads/BkVtTGxAGg.png)
6. **Detalhes avançados:**
   * **Perfil do IAM:** Selecione a `recnplay-ec2-role-<seu-nome>`.
   * No campo **Dados do usuário**, cole *exatamente* o mesmo script que você acabou de utilizar e editar para o Backend 1.
7. Revise as configurações e clique em **Executar instância**.

---
### 9. Validação e Testes Finais

Agora vamos ver a mágica do desacoplamento e da nuvem em ação!

1. Abra o seu navegador e cole o **DNS do Load Balancer** que você copiou anteriormente. Você deverá ver a página oficial do **REC'n'Play - Workshop AWS**, mostrando as variáveis injetadas automaticamente da sua instância EC2.
2. Digite uma mensagem qualquer na barra de texto e clique em **Enviar Mensagem**. 
3. *Como funciona por trás dos panos?* Essa requisição não foi direto para o banco. O Frontend empacotou isso em JSON e enviou instantaneamente para o SQS. O Worker no Backend fará um "Long Polling", removerá essa mensagem da fila e persistirá o dado no DynamoDB.
![image](https://hackmd.io/_uploads/H1X06Ge0Gx.png)
4. Clique no botão cinza **Ver Mensagens do DynamoDB** na própria página web. Uma janela sobreposta (modal) abrirá consultando via API o seu DynamoDB, mostrando o histórico processado em tempo real, informando de qual VM a requisição se originou!
![image](https://hackmd.io/_uploads/ByfyCfx0fe.png)
5. Se preferir, vá no **Console da AWS > DynamoDB > Tabelas**, clique na sua tabela e selecione **Explorar itens da tabela** para ver os dados armazenados de forma nativa.
![image](https://hackmd.io/_uploads/Byse0MlCMg.png)


![image](https://hackmd.io/_uploads/ByEX0MlCMg.png)

---

# PARTE 02: Segurança, Escalabilidade e Resiliência

Nesta etapa, vamos evoluir nossa arquitetura removendo informações "fixadas" no código, implementando acesso shell seguro sem chaves SSH e configurando o Auto Scaling.

---
## Arquiteturas

### Arquitetura Fase 02

**Modelo estrutural expandido e de escopo total**
![Fase 03](https://hackmd.io/_uploads/BkysrZNCMe.png)

**Modelo estrutural Simples**
![Fase 03 Simples](https://hackmd.io/_uploads/B1wiHbERMe.png)

---
### 10. Criação de Parâmetros no SSM Parameter Store
1. Na Console, na barra de pesquisa, procure por **Systems Manager**.
2. No menu esquerdo, em **Application Tools** (Ferramentas de Aplicações), clique em **Parameter Store** (Armazém de Parâmetros).
![image](https://hackmd.io/_uploads/HkIcAfx0fg.png)
3. Clique em **Criar parâmetro**. Você criará **três parâmetros**:

| Nome | Tipo | Valor (exemplo) |
| :--- | :--- | :--- |
| `/recnplay/<nome-sobrenome>/region` | String | `us-east-1` |
| `/recnplay/<nome-sobrenome>/sqs/queue-url` | String | *Cole a URL da sua Fila SQS* `(https://sqs.us-east-1.amazonaws.com/123456789012/recnplay-fila-registros-nome-sobrenome)` |
| `/recnplay/<nome-sobrenome>/dynamodb/table-name` | String | *Cole o nome da sua Tabela DynamoDB* `recnplay-tabela-registros-nome-sobrenome`|

![image](https://hackmd.io/_uploads/S1FMJ7gCfx.png)
![image](https://hackmd.io/_uploads/Hy5QyQg0Ml.png)

**Anote os nomes exatamente como estão**, pois serão usados no código.
![image](https://hackmd.io/_uploads/ByzebqlAfe.png)

---
### 11. Atualizar a IAM Role das EC2
Para que as instâncias consigam ler esses parâmetros de forma segura:
1. No Console, vá no serviço **IAM**.
2. Clique em **Funções** (Roles).
3. Procure pela role criada:  `recnplay-ec2-role-<seu-nome-e-sobrenome>`.
4. Clique em **Adicionar permissões** > **Anexar políticas**.
5. Pesquise, marque e anexe as seguintes políticas:
   * `AmazonSSMManagedInstanceCore` (Permite acesso shell remoto via Session Manager).
   * `AmazonSSMReadOnlyAccess` (Permite leitura do Parameter Store).
6. Clique em **Adicionar permissões**.
![image](https://hackmd.io/_uploads/HJppk7xRGl.png)
7. No Console, vá no serviço **EC2**.
8. Reinicie todas as instancias que foram criadas por você.
![image](https://hackmd.io/_uploads/HkJXeQx0fe.png)
9. Aguarde uns segundos e valide se a aplicação voltou com o **DNS do Load Balancer** que você copiou anteriormente
---
### 12. Atualizar o Código nas Instâncias (Session Manager)
Vamos atualizar as instâncias atuais para usar os parâmetros sem precisar destruí-las ainda.

#### Instância Frontend 1
1. Volte ao **Systems Manager**. No menu esquerdo, clique em **Gerenciador de sessões (Session Manager)** > **Iniciar sessão**.
![image](https://hackmd.io/_uploads/rJeOlQeAfx.png)
2. Selecione a sua EC2 de Frontend (`recnplay-frontend1...`) e inicie a sessão.
![image](https://hackmd.io/_uploads/BJcie7xRfe.png)
3. Copie o código abaixo para um bloco de notas. **Atenção:** Altere o `nome-sobrenome`, para o mesmo substituindo pelo identificador usado no Parameter Store!
![image](https://hackmd.io/_uploads/HJjkbXxCMe.png)

**Código do frontend_parte02.sh:**

```bash
sudo bash -c "cat > /opt/frontend-app/app.py" << 'OUTER_EOF'

# ====================================================
# CONFIGURAÇÃO PRINCIPAL
# ====================================================
SEU_NOME = "nome-sobrenome"
# ====================================================

import json, boto3, uuid, os, requests
from datetime import datetime, timezone
from flask import Flask, request, jsonify, render_template_string, url_for

app = Flask(__name__, static_folder='.', static_url_path='')

# 1. Recolhe os metadados da instância via IMDSv2
def get_ec2_metadata():
    meta = {
        'instance_id': 'Desconhecido',
        'private_ip': 'Desconhecido',
        'region': 'us-east-1',
        'account_id': 'Desconhecida',
        'user_id': 'Nenhuma IAM Role'
    }
    try:
        # Timeout reduzido para evitar bloqueios na aplicação caso o serviço não responda
        token_res = requests.put("http://169.254.169.254/latest/api/token", headers={"X-aws-ec2-metadata-token-ttl-seconds": "21600"}, timeout=1)
        if token_res.status_code == 200:
            headers = {"X-aws-ec2-metadata-token": token_res.text}
            
            meta['private_ip'] = requests.get("http://169.254.169.254/latest/meta-data/local-ipv4", headers=headers, timeout=1).text
            meta['instance_id'] = requests.get("http://169.254.169.254/latest/meta-data/instance-id", headers=headers, timeout=1).text
            meta['region'] = requests.get("http://169.254.169.254/latest/meta-data/placement/region", headers=headers, timeout=1).text
            
            doc_res = requests.get("http://169.254.169.254/latest/dynamic/instance-identity/document", headers=headers, timeout=1)
            if doc_res.status_code == 200:
                meta['account_id'] = doc_res.json().get('accountId', 'Desconhecida')
                
            iam_res = requests.get("http://169.254.169.254/latest/meta-data/iam/security-credentials/", headers=headers, timeout=1)
            if iam_res.status_code == 200 and iam_res.text:
                meta['user_id'] = iam_res.text
    except Exception as e:
        print(f"Erro ao aceder ao IMDS: {e}")
    return meta

# Executa a recolha para ter a região base
VM_META = get_ec2_metadata()

# 2. Inicializa o SSM usando a região detetada da VM
ssm = boto3.client('ssm', region_name=VM_META['region'])

def get_parameter(name):
    return ssm.get_parameter(Name=name, WithDecryption=True)['Parameter']['Value']

# 3. Busca dinamicamente os parâmetros no Parameter Store
REGION = get_parameter(f'/recnplay/{SEU_NOME}/region')
QUEUE_URL = get_parameter(f'/recnplay/{SEU_NOME}/sqs/queue-url')
TABLE_NAME = get_parameter(f'/recnplay/{SEU_NOME}/dynamodb/table-name')

# 4. Inicializa SQS e DynamoDB
sqs_client = boto3.client('sqs', region_name=REGION)
dynamodb = boto3.resource('dynamodb', region_name=REGION)
table = dynamodb.Table(TABLE_NAME)

# 5. Lê o ficheiro HTML guardado localmente
with open('/opt/frontend-app/index.html', 'r', encoding='utf-8') as f:
    HTML_TEMPLATE = f.read()

@app.route('/')
def index():
    html = HTML_TEMPLATE.replace('X_INSTANCE_IDX', VM_META['instance_id']) \
                        .replace('X_PRIVATE_IPX', VM_META['private_ip']) \
                        .replace('X_REGIONX', VM_META['region']) \
                        .replace('X_ACCOUNT_IDX', VM_META['account_id']) \
                        .replace('X_USER_IDX', VM_META['user_id'])
    return render_template_string(html)

@app.route('/submit', methods=['POST'])
def submit():
    try:
        data = request.json
        data['requestId'] = str(uuid.uuid4())
        sqs_client.send_message(QueueUrl=QUEUE_URL, MessageBody=json.dumps(data))
        return jsonify({"status": "success"})
    except Exception as e:
        return jsonify({"status": "error", "message": str(e)}), 500

@app.route('/messages', methods=['GET'])
def get_messages():
    try:
        response = table.scan(Limit=50)
        items = response.get('Items', [])
        items.sort(key=lambda x: x.get('processed_at', ''), reverse=True)
        return jsonify(items)
    except Exception as e:
        return jsonify({"error": str(e)}), 500

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=80)
OUTER_EOF
```
4. No terminal preto que abrir, cole o script alterado e o execute.
5. Reinicie a aplicação e verificar o status rodando:
```bash
sudo systemctl restart frontend-app.service
sudo systemctl status frontend-app.service
```

#### Instância Frontend 2
1. Volte ao **Systems Manager**. No menu esquerdo, clique em **Gerenciador de sessões (Session Manager)** > **Iniciar sessão**.
2. Selecione a sua EC2 de Frontend (`recnplay-frontend2...`) e inicie a sessão.
3. No terminal preto que abrir, execute o mesmo script já alterado que foi realizado  anteriormente.
4. Reinicie a aplicação e verificar o status rodando:
```bash
sudo systemctl restart frontend-app.service
sudo systemctl status frontend-app.service
```

**Teste Inicial:** Acesse o DNS do Load Balancer e envie mensagens para validar se a aplicação continua funcionando normalmente consumindo as variáveis dinamicamente!


#### Instâncias Backend 1
1. Volte ao **Systems Manager**. No menu esquerdo, clique em **Gerenciador de sessões (Session Manager)** > **Iniciar sessão**.
2. Selecione a sua EC2 de Frontend (`recnplay-backend1...`) e inicie a sessão.
3. Copie o código abaixo para um bloco de notas. **Atenção:** Altere o `nome-sobrenome`, para o mesmo substituindo pelo identificador usado no Parameter Store!
![image](https://hackmd.io/_uploads/H1qGuql0fe.png)

**Código do backend_parte02.sh:**

```bash
sudo bash -c "cat > /opt/backend-worker/worker.py" << 'OUTER_EOF'

# ====================================================
# CONFIGURAÇÃO PRINCIPAL
# ====================================================
SEU_NOME = "nome-sobrenome"
# ====================================================

import boto3
import json
import time
import logging
import uuid
import os
import requests
from datetime import datetime, timezone
from botocore.exceptions import ClientError

logging.basicConfig(level=logging.INFO, format='%(asctime)s - %(levelname)s - %(message)s')
logger = logging.getLogger(__name__)

# Função para descobrir a região local da instância via IMDSv2 para conectar ao SSM
def get_ec2_region():
    try:
        token_res = requests.put("http://169.254.169.254/latest/api/token", headers={"X-aws-ec2-metadata-token-ttl-seconds": "21600"}, timeout=1)
        if token_res.status_code == 200:
            headers = {"X-aws-ec2-metadata-token": token_res.text}
            return requests.get("http://169.254.169.254/latest/meta-data/placement/region", headers=headers, timeout=1).text
    except Exception as e:
        logger.error(f"Erro ao aceder ao IMDS para buscar a região: {e}")
    return 'us-east-1' # Fallback de segurança

# Inicializa o SSM Client usando a região atual
CURRENT_REGION = get_ec2_region()
ssm = boto3.client('ssm', region_name=CURRENT_REGION)

def get_parameter(name):
    return ssm.get_parameter(Name=name, WithDecryption=True)['Parameter']['Value']

# ====================================================
# BUSCA DINÂMICA DE CREDENCIAIS VIA PARAMETER STORE
# ====================================================
REGION_NAME = get_parameter(f'/recnplay/{SEU_NOME}/region')
QUEUE_URL = get_parameter(f'/recnplay/{SEU_NOME}/sqs/queue-url')
TABLE_NAME = get_parameter(f'/recnplay/{SEU_NOME}/dynamodb/table-name')
# ====================================================

sqs = boto3.client('sqs', region_name=REGION_NAME)
dynamodb = boto3.resource('dynamodb', region_name=REGION_NAME)
table = dynamodb.Table(TABLE_NAME)

def process_message(message_body):
    try:
        item = {
            'requestId': message_body.get('requestId') or str(uuid.uuid4()), 
            'vm_origem': message_body.get('vm_origem', 'Desconhecida'),
            'mensagem': message_body.get('mensagem', ''),
            'frontend_timestamp': message_body.get('timestamp', ''),
            'processed_at': datetime.now(timezone.utc).isoformat(),
            'status': 'processed'
        }
        table.put_item(Item=item)
        logger.info(f"Sucesso: Mensagem salva com requestId {item['requestId']}")
        
    except ClientError as e:
        logger.error(f"Erro no DynamoDB: {e.response['Error']['Message']}")
        raise
    except Exception as e:
        logger.error(f"Erro inesperado: {str(e)}")
        raise

def poll_queue():
    logger.info(f"Worker iniciado. Fila: {QUEUE_URL}")
    while True:
        try:
            response = sqs.receive_message(
                QueueUrl=QUEUE_URL, MaxNumberOfMessages=10, WaitTimeSeconds=20, VisibilityTimeout=30
            )
            messages = response.get('Messages', [])
            if not messages:
                continue
                
            for message in messages:
                try:
                    message_body = json.loads(message['Body'])
                    process_message(message_body)
                    sqs.delete_message(QueueUrl=QUEUE_URL, ReceiptHandle=message['ReceiptHandle'])
                except json.JSONDecodeError:
                    sqs.delete_message(QueueUrl=QUEUE_URL, ReceiptHandle=message['ReceiptHandle'])
                except Exception as e:
                    logger.warning(f"Falha na mensagem {message['MessageId']}")
                    
        except Exception as e:
            time.sleep(5)

if __name__ == '__main__':
    poll_queue()
OUTER_EOF
```
4. No terminal preto que abrir, cole o script alterado e o execute.
5. Reinicie a aplicação e verificar o status rodando:
```bash
sudo systemctl restart backend-worker.service
sudo systemctl status backend-worker.service
```

#### Instância Backend 2
1. Volte ao **Systems Manager**. No menu esquerdo, clique em **Gerenciador de sessões (Session Manager)** > **Iniciar sessão**.
2. Selecione a sua EC2 de Frontend (`recnplay-backend2...`) e inicie a sessão.
3. No terminal preto que abrir, execute o mesmo script já alterado que foi realizado  anteriormente.
4. Reinicie a aplicação e verificar o status rodando:
```bash
sudo systemctl restart backend-worker.service
sudo systemctl status backend-worker.service
```

**Teste Inicial:** Acesse o DNS do Load Balancer e envie mensagens para validar se a aplicação continua funcionando normalmente consumindo as variáveis dinamicamente!

---

### 13. Criar os Launch Templates e Auto Scaling
A força da nuvem está na automação. Se a nossa VM falhar agora, teremos que recriá-la do zero. Vamos criar os modelos (Launch Templates) e os Grupos de Auto Scaling (ASG).

**Mas antes disso, vá em EC2 > Instâncias e ENCERRE (Terminate) as instâncias originais usadas na Parte 01.**

#### Launch Template Frontend
1. Vá em EC2 > **Modelos de execução** (Launch Templates) > **Criar modelo de execução**.
2. **Nome:** `recnplay-frontend-lt-<seu-nome>`
3. **Descrição Template:** Modelo para Instâncias Frontend
![image](https://hackmd.io/_uploads/BJEkTcgRzl.png)
4. **AMI:** Amazon Linux 2023
![image](https://hackmd.io/_uploads/ryhQWsgAMe.png)
5. **Tipo de instância:** `t2.micro`
6. **Firewall (Grupos de segurança):** Selecione `recnplay-ec2-sg-<seu-nome>`
![image](https://hackmd.io/_uploads/rkIAnpl0fe.png)
7. **Detalhes avançados:** 
   * **Perfil da Instância IAM:** `recnplay-ec2-role-<seu-nome>`
![image](https://hackmd.io/_uploads/Hk5JT6eAfe.png)
   * **Dados do usuário (User Data):** Copie o código abaixo para um bloco de notas. Altere o `nome-sobrenome`, para o mesmo substituindo pelo identificador usado no Parameter Store!

**Código do frontend_parte03.sh:**

```bash
#!/bin/bash
set -e

# =====================================================================
# CONFIGURAÇÃO PRINCIPAL
# =====================================================================
SEU_NOME="nome-sobrenome"
# =====================================================================

yum update -y --security
yum install -y python3 python3-pip unzip
pip3 install flask boto3 requests

mkdir -p /opt/frontend-app

# Baixa os assets do S3
aws s3 cp s3://recnplay-workshop-aws-2026/logos.zip /opt/frontend-app/logos.zip
unzip -j /opt/frontend-app/logos.zip -d /opt/frontend-app/
rm -f /opt/frontend-app/logos.zip

# =====================================================================
# 1. CRIAR O APP PYTHON 
# =====================================================================
cat > /opt/frontend-app/app.py << 'EOF_PYTHON'
import os, json, boto3, uuid, requests
from datetime import datetime, timezone
from flask import Flask, request, jsonify, render_template_string, url_for

app = Flask(__name__, static_folder='.', static_url_path='')

def get_ec2_metadata():
    meta = {
        'instance_id': 'Desconhecido',
        'private_ip': 'Desconhecido',
        'region': 'us-east-1',
        'account_id': 'Desconhecida',
        'user_id': 'Nenhuma IAM Role'
    }
    try:
        token_res = requests.put("http://169.254.169.254/latest/api/token", headers={"X-aws-ec2-metadata-token-ttl-seconds": "21600"}, timeout=1)
        if token_res.status_code == 200:
            headers = {"X-aws-ec2-metadata-token": token_res.text}
            
            meta['private_ip'] = requests.get("http://169.254.169.254/latest/meta-data/local-ipv4", headers=headers, timeout=1).text
            meta['instance_id'] = requests.get("http://169.254.169.254/latest/meta-data/instance-id", headers=headers, timeout=1).text
            meta['region'] = requests.get("http://169.254.169.254/latest/meta-data/placement/region", headers=headers, timeout=1).text
            
            doc_res = requests.get("http://169.254.169.254/latest/dynamic/instance-identity/document", headers=headers, timeout=1)
            if doc_res.status_code == 200:
                meta['account_id'] = doc_res.json().get('accountId', 'Desconhecida')
                
            iam_res = requests.get("http://169.254.169.254/latest/meta-data/iam/security-credentials/", headers=headers, timeout=1)
            if iam_res.status_code == 200 and iam_res.text:
                meta['user_id'] = iam_res.text
    except Exception as e:
        print(f"Erro ao aceder ao IMDS: {e}")
    return meta

VM_META = get_ec2_metadata()
CURRENT_REGION = VM_META['region']

# LÊ A VARIÁVEL DE AMBIENTE INJETADA PELO SYSTEMD
YOUR_NAME = os.environ.get('SEU_NOME')

if not YOUR_NAME:
    print("ERRO CRÍTICO: A variável de ambiente SEU_NOME não foi definida.")
    exit(1)

ssm = boto3.client('ssm', region_name=CURRENT_REGION)

def get_parameter(name):
    return ssm.get_parameter(Name=name, WithDecryption=True)['Parameter']['Value']

REGION = get_parameter(f'/recnplay/{YOUR_NAME}/region')
QUEUE_URL = get_parameter(f'/recnplay/{YOUR_NAME}/sqs/queue-url')
TABLE_NAME = get_parameter(f'/recnplay/{YOUR_NAME}/dynamodb/table-name')

sqs_client = boto3.client('sqs', region_name=REGION)
dynamodb = boto3.resource('dynamodb', region_name=REGION)
table = dynamodb.Table(TABLE_NAME)

with open('/opt/frontend-app/index.html', 'r', encoding='utf-8') as f:
    HTML_TEMPLATE = f.read()

@app.route('/')
def index():
    html = HTML_TEMPLATE.replace('X_INSTANCE_IDX', VM_META['instance_id']) \
                        .replace('X_PRIVATE_IPX', VM_META['private_ip']) \
                        .replace('X_REGIONX', VM_META['region']) \
                        .replace('X_ACCOUNT_IDX', VM_META['account_id']) \
                        .replace('X_USER_IDX', VM_META['user_id'])
    return render_template_string(html)

@app.route('/submit', methods=['POST'])
def submit():
    try:
        data = request.json
        data['requestId'] = str(uuid.uuid4())
        sqs_client.send_message(QueueUrl=QUEUE_URL, MessageBody=json.dumps(data))
        return jsonify({"status": "success"})
    except Exception as e:
        return jsonify({"status": "error", "message": str(e)}), 500

@app.route('/messages', methods=['GET'])
def get_messages():
    try:
        response = table.scan(Limit=50)
        items = response.get('Items', [])
        items.sort(key=lambda x: x.get('processed_at', ''), reverse=True)
        return jsonify(items)
    except Exception as e:
        return jsonify({"error": str(e)}), 500

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=80)
EOF_PYTHON

# =====================================================================
# 2. CRIAR O HTML
# =====================================================================
cat > /opt/frontend-app/index.html << 'EOF_HTML'
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>REC'n'Play - Workshop AWS</title>
    <link rel="icon" href="{{ url_for('static', filename='recnplay.ico') }}" type="image/x-icon">
    <style>*{box-sizing:border-box;margin:0;padding:0}body{font-family:'Segoe UI',Tahoma,Geneva,Verdana,sans-serif;background:linear-gradient(to bottom,#e2e2e2 0%,#4f4f4f 100%);display:flex;justify-content:center;align-items:center;min-height:100vh;color:#333;padding:20px}.card{background-color:#fff;padding:40px;border-radius:12px;box-shadow:0 8px 16px rgba(0,0,0,.1);text-align:center;max-width:900px;width:90%;position:relative}h1{color:#2c3e50;margin-bottom:5px;font-size:2.5em}h3{color:#2c3e50;margin-bottom:20px;font-size:1.3em;text-transform:uppercase}.subtitle{font-size:1.4em;color:#e74c3c;font-style:italic;font-weight:600;margin-bottom:15px}p{font-size:1.2em;color:#555;line-height:1.5;margin-bottom:30px}.info-box{background-color:#f8f9fa;border-left:5px solid #3498db;padding:20px;border-radius:4px;text-align:left;font-size:1.1em;margin-bottom:30px;display:grid;grid-template-columns:1fr 1fr;gap:10px}.info-box .full-width{grid-column:span 2}.info-box span{font-weight:bold;color:#e74c3c;word-break:break-all}.form-section{margin-bottom:30px;display:flex;flex-direction:column;align-items:center;gap:15px}.input-group{display:flex;width:100%;gap:10px;justify-content:center}input[type="text"]{width:60%;padding:12px;border:1px solid #ccc;border-radius:6px;font-size:1em;outline:0;transition:border-color .3s}input[type="text"]:focus{border-color:#3498db}button{padding:12px 24px;background-color:#3498db;color:#fff;border:0;border-radius:6px;font-size:1em;font-weight:bold;cursor:pointer;transition:background-color .3s,transform .1s}button:hover{background-color:#2980b9}button:active{transform:scale(.98)}button:disabled{background-color:#95a5a6;cursor:not-allowed}.btn-secondary{background-color:#7f8c8d;padding:10px 20px;font-size:.9em;margin-top:-5px}.btn-secondary:hover{background-color:#636e72}#status-msg{font-size:.95em;font-weight:600;min-height:20px}.sponsors-section{border-top:1px solid #eaeaea;padding-top:20px;margin-top:10px}.sponsors-title{font-size:.9em;color:#888;margin-bottom:20px;text-transform:uppercase;letter-spacing:1px}.sponsors-logos{display:flex;justify-content:center;align-items:center;gap:40px;flex-wrap:wrap}.sponsors-logos img{width:120px;height:120px;border-radius:50%;object-fit:cover;box-shadow:0 4px 8px rgba(0,0,0,.15);background-color:#fff;transition:transform .2s}.sponsors-logos img:hover{transform:scale(1.05)}.modal-overlay{display:none;position:fixed;z-index:1000;left:0;top:0;width:100%;height:100%;background-color:rgba(0,0,0,.7);justify-content:center;align-items:center;backdrop-filter:blur(3px)}.modal-content{background-color:#fff;width:90%;max-width:600px;border-radius:12px;padding:30px;position:relative;box-shadow:0 15px 30px rgba(0,0,0,.3);display:flex;flex-direction:column;max-height:80vh}.close-btn{position:absolute;top:15px;right:20px;color:#aaa;font-size:28px;font-weight:bold;cursor:pointer;transition:color .3s}.close-btn:hover{color:#e74c3c}.modal-content h2{color:#2c3e50;margin-bottom:20px;border-bottom:2px solid #eaeaea;padding-bottom:10px;text-align:left}.mensagens-lista{overflow-y:auto;text-align:left;padding-right:10px}.msg-item{background-color:#f8f9fa;border-left:4px solid #e74c3c;padding:15px;border-radius:4px;margin-bottom:15px;box-shadow:0 2px 4px rgba(0,0,0,.05)}.msg-item .msg-meta{font-size:.85em;color:#7f8c8d;margin-bottom:8px;display:block}.msg-item .msg-texto{font-size:1.05em;color:#333}.footer-credit{margin-top:30px;padding-top:15px;border-top:1px solid #eaeaea;font-size:.9em;color:#777;display:flex;justify-content:center;align-items:center;gap:8px}.footer-credit a{text-decoration:none;color:#0077b5;font-weight:bold;transition:transform .2s}.footer-credit a:hover{transform:scale(1.1)}</style>
</head>
<body>
    <div class="card">
        <h1>Bem Vindos ao REC'n'Play</h1>
        <div class="subtitle">“O Futuro Nasce Aqui”</div>
        <h3>Workshop AWS - Arquitetura Resiliente</h3>
        <p>Parabéns, FrontEnd criado com sucesso. Seguem informações da VM:</p>
        <div class="info-box">
            <div>VM Name: <span id="vm-id">X_INSTANCE_IDX</span></div>
            <div>IP Private: <span>X_PRIVATE_IPX</span></div>
            <div>Region: <span>X_REGIONX</span></div>
            <div>Account ID: <span>X_ACCOUNT_IDX</span></div>
            <div class="full-width">User ID (IAM): <span>X_USER_IDX</span></div>
        </div>
        <div class="form-section">
            <div class="input-group">
                <input type="text" id="mensagem" placeholder="Digite uma mensagem para o DynamoDB...">
                <button id="btn-enviar" onclick="enviarMensagem()">Enviar Mensagem</button>
            </div>
            <button class="btn-secondary" onclick="abrirModal()">Ver Mensagens do DynamoDB</button>
            <div id="status-msg"></div>
        </div>
        <div class="sponsors-section">
            <div class="sponsors-title">Apoiadores</div>
            <div class="sponsors-logos">
                <a href="https://recnplay.pe" target="_blank" rel="noopener noreferrer"><img src="{{ url_for('static', filename='recnplay.png') }}" alt="Logo REC'n'Play"></a>
                <a href="https://aws.amazon.com/pt/" target="_blank" rel="noopener noreferrer"><img src="{{ url_for('static', filename='aws.png') }}" alt="Logo AWS"></a>
                <a href="https://www.pe.senac.br/" target="_blank" rel="noopener noreferrer"><img src="{{ url_for('static', filename='senac.png') }}" alt="Logo Senac"></a>
                <a href="https://escoladanuvem.org/" target="_blank"><img src="edn.png" alt="Escola da Nuvem"></a>
				<a href="https://aircompany.ai/pt/home/" target="_blank"><img src="air.png" alt="Ai/R Company"></a>
            </div>
        </div>
        <div class="footer-credit">
            Aplicação desenvolvida por: <b>Generino Bezerra</b>
            <a href="https://www.linkedin.com/in/generinobezerra/" target="_blank">
                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" fill="currentColor" viewBox="0 0 16 16"><path d="M0 1.146C0 .513.526 0 1.175 0h13.65C15.474 0 16 .513 16 1.146v13.708c0 .633-.526 1.146-1.175 1.146H1.175C.526 16 0 15.487 0 14.854zm4.943 12.248V6.169H2.542v7.225zm-1.2-8.212c.837 0 1.358-.554 1.358-1.248-.015-.709-.52-1.248-1.342-1.248S1.2 3.226 1.2 3.934c0 .694.521 1.248 1.327 1.248zm4.908 8.212V9.359c0-.216.016-.432.08-.586.173-.431.568-.878 1.232-.878.869 0 1.216.662 1.216 1.634v3.865h2.401V9.25c0-2.22-1.184-3.252-2.764-3.252-1.274 0-1.845.7-2.165 1.193v.025h-.016l.016-.025V6.169h-2.4c.03.678 0 7.225 0 7.225z"/></svg>
            </a>
        </div>
    </div>
    <div id="modal-historico" class="modal-overlay">
        <div class="modal-content">
            <span class="close-btn" onclick="fecharModal()">&times;</span>
            <h2>Histórico de Mensagens</h2>
            <div id="mensagens-lista" class="mensagens-lista"></div>
        </div>
    </div>
    <script>
        function enviarMensagem(){const e=document.getElementById("mensagem"),t=document.getElementById("btn-enviar"),n=document.getElementById("status-msg"),a=document.getElementById("vm-id").innerText,s=e.value.trim();if(!s)return n.style.color="#e74c3c",void(n.innerText="Digite uma mensagem antes de enviar.");e.disabled=!0,t.disabled=!0,t.innerText="Enviando...",n.innerText="";const o={vm_origem:a,mensagem:s,timestamp:new Date().toISOString()};fetch("/submit",{method:"POST",headers:{"Content-Type":"application/json"},body:JSON.stringify(o)}).then(e=>e.json()).then(t=>{n.style.color="#27ae60",n.innerText="Mensagem enviada com sucesso!",e.value=""}).catch(e=>{n.style.color="#e74c3c",n.innerText="Erro ao enviar a mensagem.",console.error(e)}).finally(()=>{e.disabled=!false,t.disabled=!false,t.innerText="Enviar Mensagem"})}function abrirModal(){document.getElementById("modal-historico").style.display="flex",carregarMensagens()}function fecharModal(){document.getElementById("modal-historico").style.display="none"}function carregarMensagens(){const e=document.getElementById("mensagens-lista");e.innerHTML='<p style="text-align:center; color:#888;">Buscando dados no DynamoDB...</p>',fetch("/messages").then(e=>e.json()).then(t=>renderizarMensagens(t)).catch(t=>{e.innerHTML='<p style="color:#e74c3c; text-align:center;">Erro ao carregar mensagens.</p>'})}function renderizarMensagens(e){const t=document.getElementById("mensagens-lista");if(!e||0===e.length)return void(t.innerHTML='<p style="text-align:center;">Nenhuma mensagem processada ainda.</p>');t.innerHTML=e.map(e=>{const t=new Date(e.processed_at||e.frontend_timestamp||new Date).toLocaleString("pt-BR");return`<div class="msg-item"><span class="msg-meta">🖥️ <b>VM:</b> ${e.vm_origem||"Desconhecida"} &nbsp;|&nbsp; 🕒 <b>Data:</b> ${t}</span><div class="msg-texto">${e.mensagem}</div></div>`}).join("")}
    </script>
</body>
</html>
EOF_HTML

# =====================================================================
# 3. CONFIGURAR O SERVIÇO (Injeta a variável SEU_NOME)
# =====================================================================
cat > /etc/systemd/system/frontend-app.service << EOF_SERVICE
[Unit]
Description=Frontend Web Application - REC'n'Play
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/opt/frontend-app
Environment="SEU_NOME=${SEU_NOME}"
ExecStart=/usr/bin/python3 /opt/frontend-app/app.py
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF_SERVICE

systemctl daemon-reload
systemctl enable frontend-app.service
systemctl restart frontend-app.service
```

8. Cole o script alterado no campo **Dados do usuário (User Data)**.
![image](https://hackmd.io/_uploads/rJu6NGbCGe.png)
9. Revise as configurações e clique em **Criar modelo de lançamento (Create launch template)**.

#### Launch Template Backend

1. Vá em EC2 > **Modelos de execução** (Launch Templates) > **Criar modelo de execução**.
2. **Nome:** `recnplay-backend-lt-<seu-nome>`
3. **Descrição Template:** Modelo para Instâncias Frontend
![image](https://hackmd.io/_uploads/BkP1Rax0zx.png)
4. **AMI:** Amazon Linux 2023
![image](https://hackmd.io/_uploads/SJ0eRpeCze.png)
5. **Tipo de instância:** `t2.micro`
6. **Firewall (Grupos de segurança):** Selecione `recnplay-ec2-sg-<seu-nome>`
![image](https://hackmd.io/_uploads/B1FMATlAMg.png)
7. **Detalhes avançados:** 
   * **Perfil da Instância IAM:** `recnplay-ec2-role-<seu-nome>`
![image](https://hackmd.io/_uploads/HJgVCal0ze.png)
   * **Dados do usuário (User Data):** Copie o código abaixo para um bloco de notas. Altere o `nome-sobrenome`, para o mesmo substituindo pelo identificador usado no Parameter Store!


**Código do backend_parte03.sh:**
```bash
#!/bin/bash
set -e

# =====================================================================
# CONFIGURAÇÕES PRINCIPAIS
# =====================================================================
SEU_NOME="nome-sobrenome"
# =====================================================================

yum update -y --security
yum install -y python3 python3-pip
pip3 install flask boto3 requests

mkdir -p /opt/backend-worker

cat > /opt/backend-worker/worker.py << EOF
import boto3
import json
import time
import logging
import uuid
import os
import requests
from datetime import datetime, timezone
from botocore.exceptions import ClientError

logging.basicConfig(level=logging.INFO, format='%(asctime)s - %(levelname)s - %(message)s')
logger = logging.getLogger(__name__)

def get_ec2_region():
    try:
        token_res = requests.put("http://169.254.169.254/latest/api/token", headers={"X-aws-ec2-metadata-token-ttl-seconds": "21600"}, timeout=1)
        if token_res.status_code == 200:
            headers = {"X-aws-ec2-metadata-token": token_res.text}
            return requests.get("http://169.254.169.254/latest/meta-data/placement/region", headers=headers, timeout=1).text
    except Exception as e:
        logger.error(f"Erro ao aceder ao IMDS para buscar a região: {e}")
    return 'us-east-1'

CURRENT_REGION = get_ec2_region()
YOUR_NAME = os.environ.get('SEU_NOME')

ssm = boto3.client('ssm', region_name=CURRENT_REGION)

def get_parameter(name):
    return ssm.get_parameter(Name=name, WithDecryption=True)['Parameter']['Value']

REGION_NAME = get_parameter(f'/recnplay/{YOUR_NAME}/region')
QUEUE_URL = get_parameter(f'/recnplay/{YOUR_NAME}/sqs/queue-url')
TABLE_NAME = get_parameter(f'/recnplay/{YOUR_NAME}/dynamodb/table-name')

sqs = boto3.client('sqs', region_name=REGION_NAME)
dynamodb = boto3.resource('dynamodb', region_name=REGION_NAME)
table = dynamodb.Table(TABLE_NAME)

def process_message(message_body):
    try:
        item = {
            'requestId': message_body.get('requestId') or str(uuid.uuid4()), 
            'vm_origem': message_body.get('vm_origem', 'Desconhecida'),
            'mensagem': message_body.get('mensagem', ''),
            'frontend_timestamp': message_body.get('timestamp', ''),
            'processed_at': datetime.now(timezone.utc).isoformat(),
            'status': 'processed'
        }
        table.put_item(Item=item)
        logger.info(f"Sucesso: Mensagem salva com requestId {item['requestId']}")
        
    except ClientError as e:
        logger.error(f"Erro no DynamoDB: {e.response['Error']['Message']}")
        raise
    except Exception as e:
        logger.error(f"Erro inesperado: {str(e)}")
        raise

def poll_queue():
    logger.info(f"Worker iniciado. Fila: {QUEUE_URL}")
    while True:
        try:
            response = sqs.receive_message(
                QueueUrl=QUEUE_URL, MaxNumberOfMessages=10, WaitTimeSeconds=20, VisibilityTimeout=30
            )
            messages = response.get('Messages', [])
            if not messages:
                continue
                
            for message in messages:
                try:
                    message_body = json.loads(message['Body'])
                    process_message(message_body)
                    sqs.delete_message(QueueUrl=QUEUE_URL, ReceiptHandle=message['ReceiptHandle'])
                except json.JSONDecodeError:
                    sqs.delete_message(QueueUrl=QUEUE_URL, ReceiptHandle=message['ReceiptHandle'])
                except Exception as e:
                    logger.warning(f"Falha na mensagem {message['MessageId']}")
                    
        except Exception as e:
            time.sleep(5)

if __name__ == '__main__':
    poll_queue()
EOF

cat > /etc/systemd/system/backend-worker.service << EOF
[Unit]
Description=Backend Worker Service - REC'n'Play
After=network.target

[Service]
Type=simple
User=root
WorkingDirectory=/opt/backend-worker
Environment="PYTHONUNBUFFERED=1"
Environment="SEU_NOME=${SEU_NOME}"
ExecStart=/usr/bin/python3 /opt/backend-worker/worker.py
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable backend-worker.service
systemctl restart backend-worker.service
```
8. Cole o script alterado no campo **Dados do usuário (User Data)**.
![image](https://hackmd.io/_uploads/Syfc06eCfe.png)
9. Revise as configurações e clique em **Criar modelo de lançamento (Create launch template)**.

#### Auto Scaling Group Frontend
1. No menu EC2, vá em **Grupos de Auto Scaling** e clique em **Criar grupo de Auto Scaling**.
2. **Nome:** `recnplay-asg-frontend-<seu-nome>`
3. **Modelo de execução:** Selecione o `recnplay-frontend-lt-<seu-nome>`. Clique em Próximo.
![image](https://hackmd.io/_uploads/SJQ7k0xCfe.png)
4. **Configurações de rede:**
   * **VPC:** Selecione a sua VPC `recnplay-vpc` (Não use a default).
   * **Sub-rede:** Selecione as sub-redes privadas `recnplay-vpc-subnet-private-001` e `recnplay-vpc-subnet-private-002`.
![image](https://hackmd.io/_uploads/ry-Y5AeCfg.png)
   * Clique em próximo.
5. **Balanceamento de carga:** Selecione **Anexar a um balanceador de carga existente** e escolha o target group (`recnplay-tg-front...`).
![image](https://hackmd.io/_uploads/HkDqxAl0fg.png)
6. **Verificações de integridade:** Selecione Ative as verificações de integridade do Elastic Load Balancing (em alguns momentos já está ativo)
![image](https://hackmd.io/_uploads/Hk0eFRgRGl.png)
7. **Tamanho do grupo:** Desejado 2, Mínimo 2, Máximo 4.
![image](https://hackmd.io/_uploads/HyptYRe0zl.png)
8. **Política de escalabilidade:** Média de utilização da CPU, Valor Alvo: 60. 
![image](https://hackmd.io/_uploads/r1M6Y0eCfl.png)
9. **Etiquetas:** 
   * **Chave:** Name
   * **Valor:** `recnplay-asg-frontend-<seu-nome>`
![image](https://hackmd.io/_uploads/BkvVIMZAMx.png)
10. Clique em **Create Auto Scaling group** 
#### Auto Scaling Group Backend
1. No menu EC2, vá em **Grupos de Auto Scaling** e clique em **Criar grupo de Auto Scaling**.
2. **Nome:** `recnplay-asg-backend-<seu-nome>`
3. **Modelo de execução:** Selecione o `recnplay-backend-lt-<seu-nome>`. Clique em Próximo.
![image](https://hackmd.io/_uploads/ByGX50xCGg.png)
4. **Configurações de rede:**
   * **VPC:** Selecione a sua VPC `recnplay-vpc` (Não use a default).
   * **Sub-rede:** Selecione as sub-redes privadas `recnplay-vpc-subnet-private-003` e `recnplay-vpc-subnet-private-004`.
![image](https://hackmd.io/_uploads/Skeh9Al0ze.png)
   * Clique em próximo.
5. **Balanceamento de carga:** Selecione **Sem balanceador de carga**.
![image](https://hackmd.io/_uploads/ry-7i0g0Mg.png)
6. **Verificações de integridade:** Selecione Ative as verificações de integridade do Elastic Load Balancing (em alguns momentos já está ativo)
![image](https://hackmd.io/_uploads/ryjtiRl0Me.png)
7. **Tamanho do grupo:** Desejado 1, Mínimo , Máximo 2.
![image](https://hackmd.io/_uploads/H1SV60lRzg.png)
8. **Política de escalabilidade:** Média de utilização da CPU, Valor Alvo: 60. Conclua a criação.
![image](https://hackmd.io/_uploads/r1M6Y0eCfl.png)
9. **Etiquetas:** 
   * **Chave:** Name
   * **Valor:** `recnplay-asg-backend-<seu-nome>`
![image](https://hackmd.io/_uploads/HygLIf-Rzg.png)
10. Clique em **Create Auto Scaling group** 



**Teste Inicial:** Acesse o DNS do Load Balancer e envie mensagens para validar se a aplicação continua funcionando normalmente consumindo as variáveis dinamicamente!

---

### 14. Aceleração de Borda e Cache (Amazon CloudFront)
Vamos colocar a aplicação numa CDN global para protegê-la e reduzir latência.
1. Na barra de pesquisa, digite **CloudFront** acesse o serviço.
2. Clique em **Distribuições** no menu esquerdo e depois em **Criar distribuição**.
3. **Escolha um plano** escolher o **Pague conforme o uso (Pay as you go)**, e clique no **Escolha o pagamento por uso**.
![image](https://hackmd.io/_uploads/BkQgnE-CGl.png)
4. **Nome de Distribuição** inserir `recnplay-cloudfront-<seu-nome>`, em **Tipo de distribuição**: clicar em **Configuração de website simples** e clique em próximo.
![image](https://hackmd.io/_uploads/rJJQTNWAMe.png)
5. **Origem:** Selecione o DNS do seu Elastic Load Balancer (ALB).
![image](https://hackmd.io/_uploads/r14Rn4-RMe.png)
6. **Configurações:** 
   * **Personalizar configurações de origem**, selecionar o mesmo.
   * **Protocolo:** HTTP Only.
![image](https://hackmd.io/_uploads/B1lZCVbAMe.png)
7. **Web Application Firewall (WAF):** Marque *Do not enable security protections* (para não gerar custos adicionais no laboratório).
![image](https://hackmd.io/_uploads/HJ-dRV-0zx.png)
8. Clique em **Criar distribuição**.
9. Copie o **Nome de domínio da distribuição** (ex: `d1234abcd.cloudfront.net`). Aguarde alguns minutos até o status mudar para *Implantado*.
10. Acesse esse endereço no navegador! 

---

### 🌟 Desafio Opcional
Configure o Security Group do seu Application Load Balancer para que ele **só receba tráfego vindo dos IPs do CloudFront** (Prefix Lists), bloqueando acesso direto ao endereço DNS antigo do Load Balancer!

---
**Parabéns, você concluiu o laboratório completo construindo uma infraestrutura Multi-AZ, Segura, Desacoplada, Escalável e Global!** ☁️🚀
