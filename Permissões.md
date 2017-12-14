# Esquema de permissões

O esquema de permissões será baseado nos métodos das rotas:

|  | Dados básicos do cliente | Dados do empregado | Dados agente autônomo | Demais informações do cliente |
|--|--------------------------|--------------------|-----------------------|-------------------------------|
| **Cliente - próprios dados** | GET, PUT | - | - | GET |
| **Agente autônomo - clientes gerais** | GET, POST | - | - | GET |
| **Agente autônomo - clientes próprios** | PUT, DELETE | - | - | PUT, POST, DELETE |
| **Agente autônomo - empregados** | - | GET, POST, DELETE | GET, PUT, POST, DELETE | - |
| **Empregado - clientes** | GET, POST | - | - | - |
| **Empregado - próprios dados** | - | GET, PUT | - | - |