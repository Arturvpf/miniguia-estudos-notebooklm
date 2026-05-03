# Glossário — Cloud Computing

> Termos selecionados durante o estudo. Quando há diferença de nome entre provedores, o equivalente está entre parênteses.

---

**Auto Scaling** — Ajuste automático da quantidade de instâncias de computação em resposta a métricas (CPU, fila, requisições), implementando o atributo de elasticidade.

**Availability Zone (AZ)** — Datacenter (ou grupo de datacenters) isolado dentro de uma região, conectado por rede de baixa latência. Distribuir cargas entre AZs é a forma básica de obter alta disponibilidade.

**CapEx vs OpEx** — Capital Expenditure (compra de ativos, ex.: servidores) versus Operational Expenditure (aluguel/uso). Cloud transforma CapEx em OpEx.

**CDN (Content Delivery Network)** — Rede distribuída de servidores de borda que cacheia conteúdo perto do usuário final. Ex.: CloudFront, Azure Front Door, Cloud CDN.

**Compute** — Categoria que engloba VMs, containers e funções serverless — qualquer recurso que executa código.

**Container** — Unidade leve de empacotamento que inclui aplicação e dependências. Padrão de fato: Docker. Orquestrador padrão: Kubernetes.

**Edge computing** — Processamento próximo à origem dos dados (fora do datacenter central) para reduzir latência. Complementa, não substitui, a nuvem.

**Egress** — Tráfego que **sai** da nuvem para a internet ou outra rede. Costuma ser cobrado e é uma das maiores surpresas no billing.

**Elasticidade** — Capacidade de crescer e encolher recursos de forma rápida (frequentemente automática) conforme a demanda.

**FaaS (Function as a Service)** — Modelo serverless onde você envia funções e o provedor cuida de todo o resto, escalando por requisição. Ex.: AWS Lambda.

**High Availability (HA)** — Arquitetura desenhada para minimizar downtime, geralmente distribuindo réplicas em múltiplas AZs.

**Hybrid Cloud** — Combinação de nuvem pública e privada (ou on-premises) com integração entre elas.

**IaaS (Infrastructure as a Service)** — Modelo onde você aluga infraestrutura virtualizada (VMs, redes, discos) e gerencia tudo a partir do SO para cima.

**IAM (Identity and Access Management)** — Sistema que controla quem (identidade) pode fazer o quê (permissão) sobre quais recursos. **A configuração de IAM é a fonte mais comum de incidentes em nuvem.**

**Lock-in** — Dificuldade de migrar para outro provedor por causa do uso de serviços proprietários ou APIs específicas.

**Managed Service** — Serviço onde o provedor cuida da operação (patches, backups, alta disponibilidade) e o cliente só consome.

**Multi-cloud** — Estratégia que usa **mais de um provedor público** simultaneamente (diferente de híbrido, que mistura pública + privada).

**Multi-tenancy** — Mesma infraestrutura física servindo múltiplos clientes com isolamento lógico.

**On-demand** — Modelo de cobrança em que você paga estritamente pelo uso, sem compromisso prévio.

**On-premises (on-prem)** — Infraestrutura mantida nas instalações da própria organização, oposto à nuvem pública.

**PaaS (Platform as a Service)** — Modelo onde o provedor entrega a plataforma (SO, runtime, banco) e você cuida só do código e dos dados.

**Pay-as-you-go** — Sinônimo de on-demand: paga pelo que consumir, granular por hora, minuto ou requisição.

**Pool de recursos (Resource Pooling)** — Atributo NIST: recursos do provedor são agrupados para atender muitos clientes, com alocação dinâmica.

**Provisionamento** — Ato de criar/reservar recursos. Em nuvem, é self-service e quase instantâneo.

**Public Cloud** — Infraestrutura compartilhada operada por um provedor terceiro (AWS, Azure, GCP, Oracle, IBM…).

**Private Cloud** — Infraestrutura cloud dedicada a uma única organização, podendo estar on-premises ou hospedada.

**Região (Region)** — Conjunto geográfico de datacenters do provedor. Ex.: `sa-east-1` (São Paulo, AWS).

**Reserved Instance / Savings Plan** — Compromisso de uso por 1 ou 3 anos em troca de desconto significativo (30–70%) sobre o preço on-demand.

**Responsabilidade compartilhada** — Princípio que divide deveres de segurança entre provedor (segurança DA nuvem) e cliente (segurança NA nuvem). A divisão exata depende do modelo (IaaS/PaaS/SaaS).

**SaaS (Software as a Service)** — Modelo onde o cliente apenas usa o software pronto pela internet. Ex.: Gmail, Office 365.

**Self-service sob demanda** — Atributo NIST: o usuário provisiona recursos sozinho, sem ticket nem aprovação humana do provedor.

**Serverless** — Paradigma onde o cliente não enxerga nem gerencia servidores. Engloba FaaS e serviços gerenciados que escalam a zero.

**Servidor virtual / VM** — Instância de máquina virtual em IaaS. Ex.: EC2, Azure VM, Compute Engine.

**Spot Instance / Preemptível** — VM ofertada com grande desconto sob a condição de que o provedor pode encerrá-la com aviso curto. Boa para batch tolerante a falhas.

**SLA (Service Level Agreement)** — Contrato que define garantias do provedor (ex.: 99.99% de disponibilidade) e compensações em caso de descumprimento.

**Storage class** — Categoria de armazenamento com preço e latência diferentes (hot/standard, cool/infrequent access, archive/glacier). Mover dados frios para classes baratas reduz custo significativamente.

**Tenant** — Cliente individual em um ambiente multi-tenant.

**VPC (Virtual Private Cloud)** — Rede virtual isolada dentro do provedor, onde você define sub-redes, rotas e regras de firewall. Equivalente em GCP: VPC; em Azure: VNet.

**Workload** — Carga de trabalho computacional (uma aplicação, um job batch, um banco de dados). Termo usado para discutir onde/como executar algo.

**Zona de disponibilidade** — Ver Availability Zone (AZ).
