# customer-management
Sistema de gerenciamento de clientes projetado com arquitetura moderna, preparado para atender os cenários regulatórios futuros do Brasil — incluindo suporte a Pessoa Física (CPF) e Pessoa Jurídica com CNPJ alfanumérico, conforme evolução definida pela Instrução Normativa RFB nº 2.229/2024

Customer Management Service

Este serviço é construído com foco em:

Evolução incremental do domínio

Regras de negócio no core da aplicação

Arquitetura Hexagonal (Ports & Adapters)

Prontidão para mensageria e orquestração

Uso de padrões e práticas aplicadas no mercado corporativo

🚀 Tecnologias Utilizadas
Categoria	Tecnologias
Linguagem	Java 21
Framework principal	Spring Boot 3.5.x
Arquitetura	DDD + Hexagonal Architecture
Validação de domínio	Value Objects + Rules
Persistência (Semana 2+)	MongoDB + Docker
Mensageria (Semana 6+)	Kafka
Cloud (semana 7+)	AW
Domínio de Cliente

O sistema suporta dois tipos de clientes:

Pessoa Física (CPF)

Documento numérico de 11 dígitos

Exige data de nascimento

{
  "nome": "Ana Monteiro",
  "tipo": "PESSOA_FISICA",
  "documento": "12345678901",
  "dataNascimento": "1989-11-22"
}

Pessoa Jurídica (CNPJ Alfanumérico)

14 caracteres

Letras A–Z e dígitos 0–9

Não exige data de nascimento

Representa regra vigente a partir de julho/2026

{
  "nome": "ACME LOGISTICS",
  "tipo": "PESSOA_JURIDICA",
  "documento": "AB23X9PL0001YZ"
}
