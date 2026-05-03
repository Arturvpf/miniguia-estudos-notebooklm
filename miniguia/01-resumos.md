# Resumos Estruturados — Cloud Computing

> Síntese consolidada a partir das fontes do NotebookLM. Cada bloco indica a fonte primária usada.

---

## 1. Definição formal (NIST SP 800-145)

O NIST define computação em nuvem como um **modelo para acesso ubíquo, conveniente e sob demanda, via rede, a um pool compartilhado de recursos computacionais configuráveis** (redes, servidores, armazenamento, aplicações, serviços) que podem ser **rapidamente provisionados e liberados com mínimo esforço de gerenciamento ou interação com o provedor**.

### Os 5 atributos essenciais
1. **Self-service sob demanda** — o usuário provisiona recursos sozinho, sem intervenção humana do provedor.
2. **Amplo acesso via rede** — disponível por mecanismos padrão (HTTP/HTTPS) em qualquer dispositivo.
3. **Pool de recursos** — recursos do provedor são agrupados e atendem múltiplos clientes (multi-tenant).
4. **Elasticidade rápida** — capacidade pode crescer e encolher rapidamente, frequentemente de forma automática.
5. **Serviço medido (measured service)** — uso é monitorado, controlado e reportado, dando transparência tanto ao provedor quanto ao consumidor.

> **Mnemônico:** *S-A-P-E-M* (Self-service, Amplo acesso, Pool, Elasticidade, Medido).

---

## 2. Modelos de serviço (IaaS, PaaS, SaaS) — e o "novo" FaaS

| Modelo | Você gerencia | Provedor gerencia | Exemplo AWS | Exemplo Azure | Exemplo GCP |
|--------|---------------|-------------------|-------------|----------------|-------------|
| **IaaS** (Infrastructure as a Service) | SO, runtime, app, dados | Hardware, virtualização, rede física | EC2 | Virtual Machines | Compute Engine |
| **PaaS** (Platform as a Service) | App, dados | SO, runtime, hardware | Elastic Beanstalk | App Service | App Engine |
| **SaaS** (Software as a Service) | Apenas configurações de usuário | Tudo | WorkMail | Microsoft 365 | Google Workspace |
| **FaaS / Serverless** | Código da função | Tudo, incluindo escalonamento por requisição | Lambda | Functions | Cloud Functions |

### Regra prática para escolher
- **Quanto mais alto na pilha (SaaS), menor o controle e menor o esforço operacional.**
- **Quanto mais baixo (IaaS), maior o controle e maior a responsabilidade.**
- **FaaS** é ideal para cargas event-driven e esporádicas; péssimo para workloads constantes e long-running.

---

## 3. Modelos de implantação

| Modelo | Característica | Quando usar |
|--------|----------------|-------------|
| **Pública** | Infraestrutura do provedor, multi-tenant | Maioria dos casos; melhor custo-benefício e elasticidade |
| **Privada** | Infraestrutura dedicada (on-premises ou hospedada) | Regulação pesada, dados sensíveis, controle total |
| **Híbrida** | Combina pública + privada com integração | Migração gradual, picos sazonais (cloud bursting) |
| **Multi-cloud** | Múltiplos provedores públicos | Evitar lock-in, requisitos geográficos, redundância |
| **Comunitária** | Compartilhada entre organizações com interesses comuns | Setores específicos (governo, saúde) |

---

## 4. Modelo de responsabilidade compartilhada

A responsabilidade pela segurança é **dividida** entre provedor e cliente, e a divisão **muda conforme o modelo de serviço**.

```
                  IaaS         PaaS         SaaS
Dados           Cliente      Cliente      Cliente
Identidades     Cliente      Cliente      Cliente
Aplicação       Cliente      Cliente      Provedor
Runtime/SO      Cliente      Provedor     Provedor
Virtualização   Provedor     Provedor     Provedor
Hardware        Provedor     Provedor     Provedor
```

**Regra de ouro:** **dados e identidades são SEMPRE do cliente**, em qualquer modelo. Configuração incorreta de IAM e buckets públicos por engano são as causas mais comuns de incidentes.

---

## 5. Comparativo entre os três grandes provedores

| Categoria | AWS | Azure | Google Cloud |
|-----------|-----|-------|--------------|
| Máquinas virtuais | EC2 | Virtual Machines | Compute Engine |
| Object storage | S3 | Blob Storage | Cloud Storage |
| Banco relacional gerenciado | RDS | Azure SQL Database | Cloud SQL |
| Banco NoSQL | DynamoDB | Cosmos DB | Firestore / Bigtable |
| Serverless functions | Lambda | Azure Functions | Cloud Functions |
| Kubernetes gerenciado | EKS | AKS | GKE |
| Data warehouse | Redshift | Synapse | BigQuery |
| Identidade | IAM | Entra ID (ex-Azure AD) | Cloud IAM |
| CDN | CloudFront | Front Door / CDN | Cloud CDN |
| Certificação de entrada | Cloud Practitioner (CLF-C02) | AZ-900 | Cloud Digital Leader |

### Observações de mercado
- **AWS** lidera em participação global e amplitude de catálogo.
- **Azure** domina ambientes corporativos com forte integração ao stack Microsoft.
- **GCP** é referência em dados, analytics e ML (BigQuery, Vertex AI).

---

## 6. Drivers de custo em nuvem

O modelo é **pay-as-you-go**, mas custos descontrolados são a queixa mais comum. Os principais drivers:

1. **Compute**: tempo ligado × tipo da instância. Desligar recursos não usados é o maior ganho fácil.
2. **Storage**: volume armazenado × classe (hot, cool, archive). Mover dados frios para classes baratas economiza muito.
3. **Egress de rede**: **dados que SAEM da nuvem geralmente são pagos**, dados que entram costumam ser gratuitos. Subestimar egress é erro clássico.
4. **Requisições e operações**: APIs e operações em buckets/banco são cobradas por chamada.
5. **Licenciamento embutido**: imagens com Windows Server, SQL Server etc. carregam o custo da licença.

### Modelos de precificação para reduzir custo
- **On-demand**: paga pelo uso, sem compromisso. Bom para cargas imprevisíveis.
- **Reservas (Reserved Instances / Savings Plans)**: desconto de 30–70% em troca de compromisso de 1–3 anos.
- **Spot / Preemptíveis**: até 90% de desconto, mas o provedor pode encerrar a instância a qualquer momento. Ideal para batch e workloads tolerantes a falha.
- **Camada gratuita (Free Tier)**: limites mensais grátis para experimentação.

---

## 7. Vantagens e desvantagens (visão crítica)

### Vantagens
- Elasticidade e provisionamento em minutos.
- CapEx → OpEx (sem investimento inicial pesado).
- Catálogo gigantesco de serviços gerenciados.
- Alcance global com poucos cliques (regiões e zonas de disponibilidade).

### Desvantagens / armadilhas
- **Lock-in**: serviços proprietários (DynamoDB, BigQuery) dificultam migração.
- **Custos imprevisíveis** se governança falhar.
- **Latência e soberania de dados**: nem todo workload tolera distância do datacenter.
- **Complexidade de IAM**: facilmente o item mais difícil de operar bem.
