# Cloud4ce

Contador de acessos serverless na AWS, desenvolvido como Trabalho de Conclusão de Curso da Escola da Nuvem, no programa AWS re/Start.

Site em funcionamento: https://dznuqn3lt7ecy.cloudfront.net/

Este repositório é o estudo de caso do projeto e do meu papel nele. O código do front-end da equipe está no repositório original: https://github.com/thaiscfarias-dev/serverless-access-counter

## O problema

Uma campanha digital de pré-lançamento precisava medir o interesse do público sem saber de antemão o volume de acessos. A solução tinha que funcionar bem com poucos acessos, escalar automaticamente em picos, registrar estatísticas confiáveis e manter o custo sob controle, sem servidores ligados o tempo todo.

## A solução

Uma página estática de campanha com contadores de visitas totais, visitantes únicos e visitas recorrentes. O visitante é identificado por um identificador aleatório guardado em cookie no navegador, o que permite separar primeiro acesso de retorno sem coletar dados pessoais.

## Arquitetura AWS

| Serviço | Papel no projeto |
|---|---|
| Amazon S3 | Hospedagem dos arquivos estáticos da página |
| Amazon CloudFront | Distribuição do conteúdo com baixa latência |
| AWS WAF | Proteção da aplicação contra requisições maliciosas |
| AWS Shield Standard | Proteção contra ataques DDoS |
| Amazon API Gateway | Endpoint que recebe o registro de acesso |
| AWS Lambda | Processamento do acesso e atualização dos contadores |
| Amazon DynamoDB | Armazenamento dos dados de acesso |
| Amazon CloudWatch | Logs, métricas, monitoramento e alertas |
| AWS Budgets | Acompanhamento e controle de custos |
| GitHub, CodePipeline e CodeBuild | Entrega automatizada da aplicação |

Fluxo resumido: o visitante acessa a página pelo CloudFront, o JavaScript envia o registro ao API Gateway, a função Lambda processa o evento e atualiza os contadores no DynamoDB, e a página exibe os números atualizados.

## Meu papel

Fui o Tech Lead de uma equipe de sete pessoas. Organizei a divisão de funções, acompanhei as entregas, revisei configurações e ajudei a integrar as partes do projeto.

Minhas responsabilidades diretas foram:

- Amazon S3, com a hospedagem do site estático.
- Amazon CloudFront, com a distribuição do conteúdo.
- AWS WAF, com as regras de proteção da aplicação.
- AWS Shield Standard, com a proteção contra DDoS.
- Amazon API Gateway, com o endpoint de registro de acessos.

## Custos estimados

A arquitetura serverless foi escolhida para pagar conforme o uso. Nas estimativas do projeto, o cenário base ficou em aproximadamente US$ 14 por mês, e o cenário com margem de segurança, em aproximadamente US$ 49 por mês. São estimativas de planejamento, não valores faturados.

## O que aprendi

- Desenhar uma arquitetura serverless completa, do front-end ao banco de dados.
- Proteger uma aplicação pública com WAF e Shield desde o início, e não como etapa final.
- Pensar em custo como requisito de arquitetura, com estimativas por cenário e acompanhamento com Budgets.
- Liderar tecnicamente uma equipe, dividindo responsabilidades por serviço e integrando entregas de pessoas diferentes.

## Créditos

Projeto desenvolvido em equipe no TCC da Escola da Nuvem. O front-end da campanha foi construído pela equipe e está publicado no repositório original ligado acima. Este estudo de caso registra a arquitetura, as decisões e a minha atuação no projeto.
