# Laboratório: Workflows Automatizados com AWS Step Functions

## Objetivo

Consolidar os conhecimentos sobre **automação de workflows** usando **AWS Step Functions**, entendendo como orquestrar múltiplos serviços da AWS (Lambda, S3, DynamoDB, SNS, etc.) em fluxos lógicos, resilientes e fáceis de manter.

O foco é aprender a criar, configurar e executar fluxos de trabalho (state machines) automatizados que substituem processos manuais ou scripts complexos.

---

## Passo a passo

### ⚙️ 1. Entender o que é o Step Functions

* O **AWS Step Functions** permite criar **máquinas de estado** para coordenar tarefas distribuídas.
* Cada etapa do fluxo pode chamar uma Lambda, aguardar um tempo, fazer uma escolha condicional ou invocar outros serviços.
* O fluxo é definido em **JSON (Amazon States Language)**.

Exemplo simples de definição:

```json
{
  "Comment": "Exemplo de workflow com duas etapas",
  "StartAt": "Etapa1",
  "States": {
    "Etapa1": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:REGION:ACCOUNT_ID:function:MinhaPrimeiraLambda",
      "Next": "Etapa2"
    },
    "Etapa2": {
      "Type": "Pass",
      "End": true
    }
  }
}
```

---

### 🧩 2. Criar duas funções Lambda para o fluxo

1. Acesse o console **AWS Lambda** e crie duas funções:

   * `LambdaInicio`
   * `LambdaFinal`

2. Código exemplo (Python):

`LambdaInicio`:

```python
def lambda_handler(event, context):
    print("Início do processo.")
    return {"status": "ok", "next": True}
```

`LambdaFinal`:

```python
def lambda_handler(event, context):
    print("Processo concluído!")
    return {"result": "Workflow finalizado com sucesso!"}
```

---

### 🪄 3. Criar a máquina de estado (State Machine)

1. Acesse o console **AWS Step Functions** → *Create state machine*.
2. Escolha **Author with code snippets**.
3. Selecione o tipo **Standard**.
4. Cole a definição JSON do exemplo abaixo (substitua os ARNs das Lambdas pelos seus):

```json
{
  "Comment": "Workflow simples de duas etapas",
  "StartAt": "ExecutarInicio",
  "States": {
    "ExecutarInicio": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:REGION:ACCOUNT_ID:function:LambdaInicio",
      "Next": "ExecutarFinal"
    },
    "ExecutarFinal": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:REGION:ACCOUNT_ID:function:LambdaFinal",
      "End": true
    }
  }
}
```

5. Clique em *Next*, dê um nome (ex.: `LabStepFunctionsWorkflow`) e crie a máquina.

---

### ▶️ 4. Executar o workflow

* Vá até sua máquina de estado → *Start execution*.
* Insira um JSON de entrada (opcional), por exemplo:

```json
{
  "user": "Camila",
  "timestamp": "2025-10-23T10:00:00Z"
}
```

* Clique em *Start execution*.

O console exibirá o fluxo graficamente, mostrando a transição entre estados e o resultado de cada Lambda.

---

### 📊 5. Monitorar e depurar

* Acompanhe a execução no painel visual.
* Clique em cada etapa para ver entradas, saídas e logs.
* Para erros, use o tipo de estado **Catch** e **Retry** na definição JSON.

Exemplo com tratamento de erro:

```json
"ExecutarInicio": {
  "Type": "Task",
  "Resource": "arn:aws:lambda:...:LambdaInicio",
  "Next": "ExecutarFinal",
  "Catch": [
    {
      "ErrorEquals": ["States.ALL"],
      "Next": "Falha"
    }
  ]
},
"Falha": {
  "Type": "Fail",
  "Cause": "Erro durante execução"
}
```

---

### 🧠 6. Ampliar o fluxo

* Adicione decisões com o tipo **Choice** para criar ramificações no processo.
* Use **Parallel** para executar tarefas simultâneas.
* Combine com **DynamoDB**, **SNS** ou **S3** para construir pipelines reais.

---

## 📝 Anotações e insights

**1. Step Functions = Orquestração, não execução**
Ele não executa lógica pesada, mas **coordena** serviços que fazem o trabalho (como Lambdas ou Batch Jobs).

**2. Visualização clara**
O painel gráfico ajuda a entender o fluxo, ideal para depuração e documentação.

**3. Tolerância a falhas**
Com políticas de *Retry* e *Catch*, é possível criar workflows resilientes e automáticos.

**4. Custo e performance**

* Workflows *Standard*: para processos longos e rastreáveis (duração até 1 ano).
* Workflows *Express*: para execuções de alta frequência e curta duração.

**5. Integração nativa**
Step Functions se integra com mais de 200 serviços da AWS, sem precisar de código adicional.

---

## ✅ Conclusão

Esse laboratório demonstra como usar o AWS Step Functions para automatizar e orquestrar fluxos entre diferentes serviços da AWS.
Com essa base, é possível evoluir para pipelines complexos de processamento de dados, automação de ETL, monitoramento de eventos e deploys coordenados.

> “Automação é o primeiro passo para escalabilidade.”
