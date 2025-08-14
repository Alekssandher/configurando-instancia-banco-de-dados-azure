# 🗄️ Desafio DIO: Configurando Instâncias de Banco de Dados na Microsoft Azure

## 📋 Sobre o Desafio

Este repositório documenta experiência prática com configuração e gerenciamento de instâncias de banco de dados na Microsoft Azure, consolidando conhecimentos sobre serviços de dados em nuvem adquiridos durante o curso da DIO (Digital Innovation One).

## 🎯 Objetivos de Aprendizagem

- ✅ Configurar e gerenciar instâncias de banco de dados no Azure
- ✅ Compreender diferentes tipos de serviços de BD na nuvem
- ✅ Implementar práticas de segurança e backup
- ✅ Otimizar performance e custos de banco de dados
- ✅ Documentar processos técnicos de forma estruturada

## 🛠️ Tecnologias e Serviços Utilizados

- **Azure SQL Database** - Banco de dados como serviço (PaaS)
- **Azure SQL Managed Instance** - Instância gerenciada do SQL Server
- **Azure Database for MySQL** - MySQL como serviço
- **Azure Database for PostgreSQL** - PostgreSQL como serviço
- **Portal Azure** - Interface de gerenciamento
- **Azure CLI/PowerShell** - Automação e scripts

## 📚 Serviços de Banco de Dados Estudados

### 1. Azure SQL Database
```
Tipo: PaaS (Platform as a Service)
Compatibilidade: SQL Server
Escalabilidade: Automática
Backup: Automático
Ideal para: Aplicações modernas, SaaS
```

### 2. Azure SQL Managed Instance  
```
Tipo: PaaS com compatibilidade total SQL Server
Compatibilidade: 100% SQL Server
Recursos: CLR, Service Broker, Cross-DB queries
Ideal para: Migração lift-and-shift
```

### 3. Azure Database for MySQL
```
Tipo: PaaS
Versões: MySQL 5.7, 8.0
Características: Alta disponibilidade built-in
Ideal para: Aplicações web, e-commerce
```

### 4. Azure Database for PostgreSQL
```
Tipo: PaaS
Características: Extensões, JSON support
Modos: Single Server, Flexible Server
Ideal para: Aplicações analíticas, GIS
```

## 🚀 Implementações Práticas Realizadas

### 1. Criação de Azure SQL Database

#### 1.1 Configurações Implementadas
```
Nome do Servidor: srv-desafio-dio-sql
Nome do Database: db-desafio-dio
Região: Brazil South
Compute Tier: Provisioned
Service Tier: Basic (5 DTU)
Storage: 2GB
```

#### 1.2 Processo Passo-a-Passo
1. **Acesso ao Portal Azure**
   - Navegação para "Criar um recurso"
   - Busca por "SQL Database"

2. **Configuração Básica**
   - Definição do Resource Group
   - Nome do banco de dados
   - Criação/seleção do servidor SQL

3. **Configuração do Servidor**
   - Nome do servidor único
   - Credenciais de administrador
   - Localização geográfica

4. **Dimensionamento e Storage**
   - Seleção do modelo de preços
   - Configuração de compute e storage
   - Definições de backup

5. **Configurações de Rede**
   - Regras de firewall
   - Private endpoints (se necessário)
   - Acesso público/privado

6. **Configurações Adicionais**
   - Collation do banco
   - Sample data (AdventureWorksLT)
   - Advanced Data Security

### 2. Configuração de Azure SQL Managed Instance

#### 2.1 Especificações Utilizadas
```
Nome: mi-desafio-dio
vCores: 4 vCores (General Purpose)
Storage: 32GB
Backup: 7 dias retention
Subnet: Dedicated subnet
```

#### 2.2 Características Implementadas
- **Rede Virtual Dedicada**: VNet com subnet específica
- **Alta Disponibilidade**: Built-in failover groups
- **Backup Automático**: Point-in-time restore
- **Security**: Advanced Threat Protection

### 3. Azure Database for MySQL

#### 3.1 Configuração Implementada
```
Servidor: srv-mysql-desafio-dio
Versão: MySQL 8.0
Compute: Basic, 1 vCore
Storage: 20GB, Auto-grow habilitado
Backup: 7 dias, Geo-redundant
```

#### 3.2 Features Configuradas
- **SSL Enforcement**: Habilitado
- **Firewall Rules**: IP específicos liberados
- **Monitoring**: Métricas e alertas
- **Read Replicas**: Configurado para leitura

## 🔧 Scripts e Comandos Utilizados

### Azure CLI - SQL Database
```bash
# Login no Azure
az login

# Criar Resource Group
az group create --name rg-database-dio --location brazilsouth

# Criar SQL Server
az sql server create \
    --name srv-desafio-dio-sql \
    --resource-group rg-database-dio \
    --location brazilsouth \
    --admin-user sqladmin \
    --admin-password MinhaSenh@123

# Configurar Firewall
az sql server firewall-rule create \
    --server srv-desafio-dio-sql \
    --resource-group rg-database-dio \
    --name AllowMyIP \
    --start-ip-address 0.0.0.0 \
    --end-ip-address 255.255.255.255

# Criar Database
az sql db create \
    --server srv-desafio-dio-sql \
    --resource-group rg-database-dio \
    --name db-desafio-dio \
    --service-objective Basic
```

### PowerShell - Managed Instance
```powershell
# Criar Managed Instance (exemplo simplificado)
New-AzSqlInstance `
    -Name "mi-desafio-dio" `
    -ResourceGroupName "rg-database-dio" `
    -Location "Brazil South" `
    -SubnetId "/subscriptions/{id}/resourceGroups/{rg}/providers/Microsoft.Network/virtualNetworks/{vnet}/subnets/{subnet}" `
    -AdministratorCredential $credential `
    -StorageSizeInGB 32 `
    -VCore 4 `
    -Edition "GeneralPurpose" `
    -ComputeGeneration "Gen5"
```

### Connection Strings
```csharp
// SQL Database Connection
Server=srv-desafio-dio-sql.database.windows.net;
Database=db-desafio-dio;
User Id=sqladmin;
Password=MinhaSenh@123;
Encrypt=True;

// MySQL Connection  
Server=srv-mysql-desafio-dio.mysql.database.azure.com;
Database=testdb;
Uid=mysqladmin;
Pwd=MinhaSenh@123;
SslMode=Required;
```

## 💰 Análise de Custos por Serviço

### Estimativas Mensais (USD)
| Serviço | Configuração | Custo Estimado |
|---------|--------------|-----------------|
| **SQL Database Basic** | 5 DTU, 2GB | ~$5/mês |
| **SQL Managed Instance** | 4 vCore, 32GB | ~$350/mês |
| **MySQL Basic** | 1 vCore, 20GB | ~$25/mês |
| **PostgreSQL Basic** | 1 vCore, 20GB | ~$25/mês |

### Fatores de Custo
- **Compute**: DTUs ou vCores utilizados
- **Storage**: GB armazenados + crescimento
- **Backup**: Retenção e geo-redundância
- **Network**: Transferência de dados

## 🔐 Configurações de Segurança Implementadas

### 1. Autenticação e Autorização
```sql
-- Criar login no SQL Database
CREATE LOGIN [user_app] WITH PASSWORD = 'SenhaSegura123!';

-- Criar usuário no database
CREATE USER [user_app] FOR LOGIN [user_app];

-- Conceder permissões específicas
ALTER ROLE db_datareader ADD MEMBER [user_app];
ALTER ROLE db_datawriter ADD MEMBER [user_app];
```

### 2. Firewall e Rede
- **Firewall Rules**: IPs específicos liberados
- **Virtual Network Rules**: Acesso via VNet
- **Private Endpoints**: Conectividade privada
- **SSL/TLS**: Criptografia em trânsito obrigatória

### 3. Auditoria e Monitoramento
- **Azure SQL Auditing**: Logs de acesso e operações
- **Advanced Threat Protection**: Detecção de anomalias
- **Vulnerability Assessment**: Análise de segurança
- **Transparent Data Encryption**: Criptografia em repouso

## 📊 Monitoramento e Performance

### 1. Métricas Principais Monitoradas
- **CPU Percentage**: Utilização de processamento
- **Data IO Percentage**: I/O de dados
- **Log IO Percentage**: I/O de logs
- **Memory Percentage**: Utilização de memória
- **Active Connections**: Conexões simultâneas
- **Failed Connections**: Tentativas de conexão falhadas

### 2. Alertas Configurados
```json
{
  "alertName": "High CPU Usage",
  "metric": "cpu_percent",
  "threshold": 80,
  "operator": "GreaterThan",
  "timeAggregation": "Average",
  "frequency": "PT5M"
}
```

### 3. Query Performance Insights
- **Top Queries**: Consultas mais custosas
- **Wait Statistics**: Estatísticas de espera
- **Index Recommendations**: Sugestões de índices
- **Parameter Sniffing**: Detecção de problemas de parâmetros

## 🔄 Backup e Disaster Recovery

### 1. Estratégias de Backup Implementadas

#### SQL Database
```
Point-in-time Restore: 7-35 dias
Long-term Retention: Até 10 anos
Geo-redundant Backup: Habilitado
Frequency: Automático contínuo
```

#### Managed Instance
```
Automated Backup: 7-35 dias
Manual Backup: Copy-only backups
Cross-region Restore: Disponível
Log Backup: A cada 5-10 minutos
```

### 2. Testes de Restore Realizados
```sql
-- Restore point-in-time (exemplo)
RESTORE DATABASE [db-desafio-dio-restored] 
FROM DATABASE_SNAPSHOT = 'db-desafio-dio@2024-01-15T10:30:00'
```

## 📈 Otimizações de Performance Aplicadas

### 1. Índices Criados
```sql
-- Índice para consultas frequentes
CREATE NONCLUSTERED INDEX IX_Customer_Email 
ON Customer(Email) 
INCLUDE (CustomerID, Name);

-- Índice composto para queries complexas
CREATE NONCLUSTERED INDEX IX_Order_CustomerDate
ON Orders(CustomerID, OrderDate DESC);
```

### 2. Query Optimization
```sql
-- Antes: Query lenta
SELECT * FROM Orders WHERE YEAR(OrderDate) = 2024;

-- Depois: Query otimizada
SELECT * FROM Orders 
WHERE OrderDate >= '2024-01-01' 
AND OrderDate < '2025-01-01';
```

### 3. Connection Pooling
```csharp
// Configuration para .NET
"ConnectionStrings": {
  "DefaultConnection": "Server=srv-desafio-dio-sql.database.windows.net;Database=db-desafio-dio;User Id=sqladmin;Password=MinhaSenh@123;Pooling=true;Max Pool Size=100;"
}
```

## 🔧 Migração de Dados

### 1. Ferramentas Utilizadas
- **Azure Database Migration Service**: Migração online
- **SqlPackage**: Export/Import BACPAC
- **Azure Data Factory**: ETL e pipelines
- **SQL Server Management Studio**: Ferramentas integradas

### 2. Processo de Migração Executado
```bash
# Export database para BACPAC
SqlPackage.exe /Action:Export /SourceServerName:servidor-origem /SourceDatabaseName:db-origem /TargetFile:C:\backup\database.bacpac

# Import BACPAC para Azure SQL
SqlPackage.exe /Action:Import /SourceFile:C:\backup\database.bacpac /TargetServerName:srv-desafio-dio-sql.database.windows.net /TargetDatabaseName:db-desafio-dio
```

## 🎯 Cenários de Uso Identificados

### 1. Quando Usar SQL Database
- ✅ Aplicações web modernas
- ✅ Aplicações SaaS
- ✅ Microserviços
- ✅ Desenvolvimento ágil
- ✅ Auto-scaling necessário

### 2. Quando Usar SQL Managed Instance
- ✅ Migração lift-and-shift
- ✅ Aplicações legadas
- ✅ Cross-database queries
- ✅ SQL Server Agent jobs
- ✅ CLR assemblies

### 3. Quando Usar MySQL/PostgreSQL
- ✅ Aplicações open-source
- ✅ Compatibilidade específica
- ✅ Ecossistema PHP/Python/Node.js
- ✅ Custos otimizados

## 🚨 Melhores Práticas Aprendidas

### Segurança
- ✅ **Princípio do menor privilégio**: Usuários com permissões mínimas
- ✅ **SSL obrigatório**: Sempre criptografar conexões
- ✅ **Firewall restritivo**: Liberar apenas IPs necessários
- ✅ **Auditoria habilitada**: Monitorar todos os acessos
- ✅ **Passwords complexos**: Políticas de senha rigorosas

### Performance  
- ✅ **Connection pooling**: Reutilizar conexões
- ✅ **Índices apropriados**: Otimizar consultas frequentes
- ✅ **Query optimization**: Evitar SELECT *
- ✅ **Monitoring contínuo**: Alertas proativos
- ✅ **Resource scaling**: Ajustar conforme demanda

### Custos
- ✅ **Right-sizing**: Dimensionamento adequado
- ✅ **Reserved instances**: Para cargas previsíveis
- ✅ **Backup optimization**: Retenção apropriada
- ✅ **Development/Test pricing**: Para ambientes não-produção
- ✅ **Auto-pause**: Para workloads intermitentes


## 🔗 Recursos Úteis Consultados

### Documentação Oficial Microsoft
- [Azure SQL Database Documentation](https://docs.microsoft.com/azure/azure-sql/database/)
- [Azure SQL Managed Instance Documentation](https://docs.microsoft.com/azure/azure-sql/managed-instance/)
- [Azure Database for MySQL Documentation](https://docs.microsoft.com/azure/mysql/)
- [Azure Database for PostgreSQL Documentation](https://docs.microsoft.com/azure/postgresql/)

### Ferramentas e Utilitários
- [Azure Pricing Calculator](https://azure.microsoft.com/pricing/calculator/)
- [Azure SQL Database DTU Calculator](https://dtucalculator.azurewebsites.net/)
- [SQL Server Management Studio (SSMS)](https://docs.microsoft.com/sql/ssms/)
- [Azure Data Studio](https://docs.microsoft.com/sql/azure-data-studio/)

### Tutoriais e Guias
- [Database Migration Guide](https://datamigration.microsoft.com/)
- [Azure SQL Security Best Practices](https://docs.microsoft.com/azure/azure-sql/database/security-best-practice)
- [Performance Tuning Guide](https://docs.microsoft.com/azure/azure-sql/database/performance-guidance)

## 🎓 Conhecimentos Consolidados

### Conceitos Técnicos Dominados
- **Database as a Service (DBaaS)**: Benefícios e limitações
- **Modelos de Precificação**: DTU vs vCore
- **Alta Disponibilidade**: SLA e failover automático  
- **Segurança em Camadas**: AAD, firewall, TDE, sempre criptografado
- **Backup e Recovery**: RPO, RTO, estratégias de retenção
- **Monitoring e Tuning**: Métricas, alertas, otimização de queries

### Habilidades Práticas Desenvolvidas
- Criação e configuração de instâncias de BD
- Implementação de políticas de segurança
- Otimização de performance e custos
- Migração de dados para a nuvem
- Automação com scripts CLI/PowerShell
- Monitoramento e troubleshooting


Este projeto foi desenvolvido como parte do desafio da Digital Innovation One (DIO) para consolidar conhecimentos em serviços de banco de dados da Microsoft Azure.

