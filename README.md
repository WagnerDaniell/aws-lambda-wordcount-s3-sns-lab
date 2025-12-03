# 🎯 AWS Lambda Challenge Lab: Sistema de Contagem de Palavras com S3 e SNS

![AWS Lambda](https://img.shields.io/badge/AWS-Lambda-orange?logo=awslambda) ![S3](https://img.shields.io/badge/Storage-S3-blue) ![SNS](https://img.shields.io/badge/Messaging-SNS-green) ![Python](https://img.shields.io/badge/Python-3.10-yellow)

## 📋 Objetivos do Laboratório

Após concluir este laboratório, você será capaz de:
- 🏗️ Criar uma função Lambda para contar palavras em arquivos de texto
- ⚡ Configurar um bucket S3 para invocar Lambda automaticamente
- 📧 Criar um tópico SNS para reportar resultados por e-mail
- 🔗 Integrar múltiplos serviços AWS em uma solução serverless

## 🏗️ Cenário da Arquitetura

| Componente | Serviço AWS | Função | Configuração |
|------------|-------------|--------|--------------|
| **Armazenamento** | Amazon S3 | Recebe uploads de arquivos de texto | Bucket: `wordcount-wagner` |
| **Processamento** | AWS Lambda | Conta palavras nos arquivos | Python 3.10, x86_64 |
| **Mensageria** | Amazon SNS | Envia resultados por e-mail | Tópico: `WordCountTopic` |
| **Permissões** | IAM Role | Controla acesso entre serviços | `LambdaAccessRole` |
| **Evento** | S3 Notification | Dispara a Lambda automaticamente | Evento `s3:ObjectCreated:Put` |

## 🚀 Execução Passo a Passo

### 1. **Criação do Bucket S3**
```bash
# Bucket criado via Console AWS
Nome: wordcount-wagner
Região: us-west-2 (Oregon)
```
![Bucket S3 Criado](images/foto1.jpeg)

### 2. **Configuração do Tópico SNS**
```bash
# Tópico SNS para notificações
Nome: WordCountTopic
ARN: arn:aws:sns:us-west-2:755583488663:WordCountTopic
Assinatura: Email (wagnerdaniel06@gmail.com)
```
![Tópico SNS](images/foto2.jpeg)
![Assinatura SNS](images/foto3.jpeg)

### 3. **Criação da Função Lambda**
```python
# Código da função Lambda (lambda_function.py)
import boto3
import urllib.parse

s3 = boto3.client('s3')
sns = boto3.client('sns')

SNS_TOPIC_ARN = "arn:aws:sns:us-west-2:755583488663:WordCountTopic"

def lambda_handler(event, context):
    # Obtém bucket e arquivo do evento S3
    bucket = event['Records'][0]['s3']['bucket']['name']
    key = urllib.parse.unquote_plus(event['Records'][0]['s3']['object']['key'])
    
    # Baixa o arquivo
    response = s3.get_object(Bucket=bucket, Key=key)
    text = response['Body'].read().decode('utf-8')
    
    # Conta palavras
    word_count = len(text.split())
    
    # Mensagem final
    message = f"The word count in the {key} file is {word_count}."
    
    # Publica no SNS
    sns.publish(
        TopicArn=SNS_TOPIC_ARN,
        Message=message,
        Subject='Word Count Result'
    )
    
    return {
        "status": "success",
        "file": key,
        "words": word_count
    }
```
![Configuração Lambda](images/foto4.jpeg)
![Código Lambda](images/foto6.jpeg)
![Função Lambda Criada](images/foto5.jpeg)

### 4. **Configuração do Gatilho S3**
```yaml
# Event Notification no bucket S3
Nome: invokeLambdaOnUpload
Evento: s3:ObjectCreated:Put
Filtro: .txt
Destino: Lambda Function (WordCountFunction)
```
![Gatilho S3](images/foto7.jpeg)

### 5. **Teste do Sistema**
```bash
# Upload do arquivo de teste
Arquivo: testlambda.txt
Tamanho: 26 bytes
Conteúdo: "Este é um arquivo de teste"
```
![Upload do Arquivo](images/foto8.jpeg)

### 6. **Resultado do Processamento**
```text
# E-mail recebido via SNS
Assunto: Word Count Result
Corpo: The word count in the testlambda.txt file is 6.
```
![E-mail de Resultado](images/foto9.jpeg)

## 🏗️ Arquitetura Técnica Detalhada

### **Fluxo de Dados**
1. 📤 **Upload**: Usuário envia arquivo `.txt` para o bucket S3
2. 🔔 **Evento**: S3 detecta `Put` e dispara notificação
3. ⚡ **Processamento**: Lambda é invocada com dados do evento
4. 📥 **Download**: Lambda baixa o arquivo do S3
5. 🔢 **Contagem**: Processa texto e conta palavras
6. 📧 **Notificação**: Envia resultado para tópico SNS
7. 📨 **Distribuição**: SNS envia e-mail para assinante

### **Configurações Técnicas**
- **Região AWS**: us-west-2 (Oregon)
- **Runtime Lambda**: Python 3.10
- **Arquitetura**: x86_64
- **Permissões IAM**: `LambdaAccessRole` com políticas:
  - `AWSLambdaBasicExecutionRole`
  - `AmazonSNSFullAccess`
  - `AmazonS3FullAccess`
  - `CloudWatchFullAccess`

### **Política de Evento S3**
```json
{
  "Event": "s3:ObjectCreated:Put",
  "Filter": {
    "Key": {
      "FilterRules": [{"Name": "suffix", "Value": ".txt"}]
    }
  },
  "Destination": "arn:aws:lambda:us-west-2:755583488663:function:WordCountFunction"
}
```

## 📊 Conclusões e Aprendizados

### ✅ **Competências Desenvolvidas**
- **Integração Serverless**: Conectou S3 → Lambda → SNS sem servidores gerenciados
- **Programação AWS SDK**: Usou Boto3 para interagir com múltiplos serviços
- **Gerenciamento de Eventos**: Configurou gatilhos baseados em eventos S3
- **Processamento de Texto**: Implementou lógica de contagem de palavras
- **Notificações**: Configurou sistema de alerta por e-mail

### 🎯 **Lições Aprendidas**
1. **Serverless é Event-Driven**: A arquitetura reage a eventos (upload de arquivos)
2. **IAM é Fundamental**: Permissões adequadas são críticas para integração
3. **Debugging Distribuído**: Logs no CloudWatch ajudam a rastrear execução
4. **Custos Otimizados**: Paga-se apenas pelo tempo de execução da Lambda

### 💡 **Aplicações Práticas**
- **Processamento de Documentos**: Analisar relatórios, contratos, artigos
- **Monitoramento de Logs**: Contar erros em arquivos de log
- **Análise de Conteúdo**: Processar feedbacks, reviews, comentários
- **Workflows Automatizados**: Pipeline de processamento de dados

## 📚 Recursos Adicionais

### **Documentação Oficial AWS**
- [📘 AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [📗 Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [📙 Amazon SNS Developer Guide](https://docs.aws.amazon.com/sns/latest/dg/welcome.html)

### **Tutoriais Relacionados**
- [🔗 Using Lambda with S3](https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html)
- [🔗 SNS Message Filtering](https://docs.aws.amazon.com/sns/latest/dg/sns-message-filtering.html)
- [🔗 IAM Roles for Lambda](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html)

### **Próximos Passos**
1. **Adicionar Monitoramento**: CloudWatch Metrics e Dashboards
2. **Implementar Retry Logic**: DLQ para mensagens falhas
3. **Adicionar Autenticação**: Cognito para uploads seguros
4. **Escalar Processamento**: Processar múltiplos arquivos simultaneamente

---

**Laboratório Concluído com Sucesso!** ✅  
*Arquitetura serverless implementada: S3 (storage) → Lambda (compute) → SNS (messaging)*