# Atendimento comercial automatizado com IA — estudo de caso

Arquitetura de automação que transforma conversas de mensageria em orçamentos estruturados, conectando IA, cache de contexto e banco de dados relacional com busca vetorial. Projeto desenvolvido para a operação comercial da Vitrine Móveis.

## Problema

Operações que vendem por mensageria recebem pedidos em texto, áudio, imagem e documentos, com múltiplos vendedores e alto volume. Sem automação, a informação se perde entre telas, o orçamento depende de trabalho manual e não há histórico confiável da negociação.

## Arquitetura

Mensageria (Poli) → n8n (orquestração, 107 nós) → PostgreSQL/Supabase

- Entrada multimodal: texto, áudio com transcrição, imagem com análise visual e documentos PDF/Word/Excel com extração de conteúdo
- Identificação: normalização de telefone, distinção cliente × vendedor e cadastro progressivo
- Contexto: Redis para cache e agrupamento de mensagens
- IA: LLM com saída estruturada, normalização semântica e interpretação de intenção
- Regras de negócio em JavaScript
- Dados: clientes, vendedores com territórios, produtos com embedding vetorial, mix ideal por categoria, orçamentos com itens, versões, eventos e frete

## Decisões técnicas

- Saída estruturada da IA: parsers garantem que a interpretação do modelo vire dado processável.
- Busca semântica + mix ideal: embeddings encontram o produto pelo significado; o mix ideal aplica a estratégia comercial.
- Orçamento versionado: cada versão guarda snapshot e PDF, com eventos auditáveis.
- Estado fora do fluxo: Redis e PostgreSQL guardam contexto e status.
- Distribuição por território: vendedores vinculados à conversa por regras explícitas e rastreáveis.

## Stack

n8n · JavaScript · OpenAI (LLM, transcrição e visão) · PostgreSQL/Supabase · busca vetorial · Redis · APIs de mensageria

## Sobre este repositório

Documentação do estudo de caso. O workflow de produção e dados de clientes não são publicados por conterem regras e informações da operação.

Autor: Bruno Salgado — Gestão de Automação, IA e Integração de Sistemas (ATCOS AI).
