# lgpd-implementation

Esta é uma *skill* (habilidade) focada em auditar, revisar e implementar adequações à LGPD (Lei Geral de Proteção de Dados) em produtos digitais, fluxos de dados e operações de software.

## 🎯 Objetivo

Transformar pedidos vagos de "adequação à LGPD" em:
- Diagnósticos técnicos baseados em evidências (código, banco de dados, documentação).
- Planos de remediação acionáveis e priorizados por risco.
- Mudanças concretas na arquitetura ou código do produto, quando solicitado.

## 🛠 Modos de Trabalho

A skill pode operar em três modos distintos:

1. **Modo Auditoria**: Ideal para validar o estado atual de um projeto, apontar vulnerabilidades, descobrir lacunas e entregar achados priorizados.
2. **Modo Implementação**: Vai além do diagnóstico, propondo e aplicando mudanças em código, schemas, endpoints e artefatos do projeto, com critérios objetivos de validação.
3. **Modo Cobertura Normativa**: Realiza um mapeamento sistemático da aderência aos requisitos da LGPD, gerando um mapa de cobertura por blocos legais.

## 📋 Como Funciona

O protocolo de atuação da skill envolve:
- Delimitação do escopo (tipos de dados, titulares, sistemas envolvidos).
- Identificação do regime de aplicação (ex.: setor privado, poder público).
- Inspeção profunda da realidade do projeto (código fonte, migrations, APIs, logs, contratos).
- Aplicação de frameworks de controle e matrizes normativas de privacidade.
- Priorização de riscos e proposição de ações de remediação claras.

## ⚠️ Aviso Legal

**Esta ferramenta não substitui o aconselhamento jurídico formal, a figura do DPO (Encarregado de Dados) ou avaliações regulatórias completas.** Ela serve para apoiar a implementação técnica e identificar riscos em nível de engenharia e operações.

## ⚙️ Requisitos

- Acesso de leitura ao *filesystem* para inspecionar código-fonte, configurações, arquivos de dependência e documentação do projeto.
