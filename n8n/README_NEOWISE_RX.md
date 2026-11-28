# NEOWISE 5.6 | Pipeline B2B RX Unificado — revisão defensiva

> **Status:** proposta de workflow para importar e testar no n8n. **Não executado, não publicado em produção, sem envios de WhatsApp.**

## Arquivo
- `n8n/NEOWISE_5_6_Pipeline_B2B_RX_corrigido.json`

## Correções efetuadas

1. Recriados os campos `position` inválidos do JSON original e padronizadas as oito posições.
2. Entrada normalizada em Code node com checagem de CNPJ (dígitos verificadores), empresa e domínio.
3. **Bloqueio por padrão**: o fluxo só passa pela porta de auditoria quando há token de aplicação configurado, token correto no cabeçalho, `osint_autorizado: true` e domínio na lista `NEOWISE_ALLOWED_DOMAINS`. Ausência de autorização retorna resultado bloqueado.
4. `httpRequest` usa query parameters com codificação própria, em vez de interpolar parâmetros de usuário na URL.
5. Dois serviços independentes entram em Merge `combineByPosition`; os resultados são lidos por nome de nó.
6. Removida a sondagem SMTP Reacher e a geração de endereço fictício `contato@dominio`.
7. Eliminadas alegações falsas: **CNPJ fornecido não prova situação ativa; ausência de achados de secrets não prova baixo risco; recuperação judicial não pode ser marcada ausente sem consulta; município de obra não prova dor de frete.**
8. A resposta cria apenas **rascunho de mensagem** e **fila pendente**, exigindo validação de contato, deduplicação, revisão, autorização e respeito ao opt-out. Não realiza envio nem altera CRM.
9. Separados os CNPJs CFR `23.873.844/0001-42` e Cordeiro `71.449.201/0003-80`. Receita liquidada e comissão inicial são zero. Preço A COTAR, prazo e disponibilidade A CONFIRMAR, frete separado.

## Configuração obrigatória no n8n

Definir via ambiente do servidor e **nunca em commits**:
- `NEOWISE_WEBHOOK_TOKEN`: token aleatório de alta entropia, com **24 caracteres ou mais**.
- `NEOWISE_ALLOWED_DOMAINS`: domínios de propriedade da operação ou com autorização expressa, separados por vírgula.
- `NEOWISE_OSINT_API_URL`: URL completa do endpoint OSINT autorizado.
- `NEOWISE_AUDIT_API_URL`: URL completa do endpoint de auditoria autorizado.

O n8n pode restringir o acesso a variáveis de ambiente em expressões/Code nodes conforme sua configuração. Validar essa política no ambiente antes de ativar. **Jamais expor o webhook sem autenticação no proxy/API gateway, rate limiting e HTTPS.** O cabeçalho funciona como controle em profundidade, não substitui a segurança de borda.

`localhost` do n8n pode não ser o mesmo host dos serviços se estiver em contêiner Docker. Use nomes de serviços internos na rede autorizada, resolvidos e testados pelo operador.

O workflow pressupõe que os dois endpoints HTTP existem e retornam JSON com contratos compatíveis. Nenhuma integração externa foi testada. Caso o serviço de auditoria de secrets seja ativado, seu escopo deve ser estritamente o repositório/domínio de propriedade da organização ou explicitamente autorizado.

## Exemplo de solicitação para teste controlado

```http
POST /webhook-test/pipeline-b2b-rx HTTP/1.1
Content-Type: application/json
x-neowise-token: <TOKEN_DO_AMBIENTE>

{
  "empresa": "Empresa de Teste",
  "cnpj": "<CNPJ_VALIDO_AUTORIZADO>",
  "dominio": "dominio-autorizado.example",
  "municipio_obra": "Sarapuí",
  "sede_municipio": "Sorocaba",
  "oferta_cfr": "Compactador e gerador",
  "oferta_mro": "Abrasivos e EPIs",
  "osint_autorizado": true,
  "opt_out": false
}
```

## Plano de testes antes de produção

| Caso | Resultado esperado |
|---|---|
| JSON importado | n8n mostra 8 nós conectados, sem campos `position` vazios |
| Token ausente/incorreto | Resposta bloqueada, nenhuma chamada aos serviços |
| CNPJ inválido | Resposta bloqueada |
| Domínio não incluído na allowlist | Resposta bloqueada |
| `osint_autorizado` ausente/false | Resposta bloqueada |
| Serviços técnicos indisponíveis | Resposta `VERIFICACAO_PENDENTE`, nunca classificação `BAIXO` |
| Sem achados de secrets | `SEM_ACHADOS_REPORTADOS_NAO_GARANTE_SEGURANCA` |
| Opt-out true | Fila WhatsApp bloqueada |
| Lead válido autorizado | Gera dossiê de consulta e rascunho; **sem enviar WhatsApp** |
| Mesmo CNPJ + obra | Mesmo `chave_dedupe`; deduplicação persistente precisa ser feita no CRM |

## Limitações atuais

- A deduplicação é apenas uma chave, não uma consulta ao banco de 361 leads.
- Não há consulta oficial de CNPJ, falência/recuperação, licitações, contratos, distância logística ou validação real de telefone.
- A aprovação humana e o histórico de opt-out precisam existir em uma base persistente antes de habilitar qualquer transmissão.
- Para produção: adicionar armazenamento seguro, autenticação de rede, auditoria de aprovações, política LGPD e testes de integração ponta a ponta.

**Nenhuma execução de Nmap, Maltego, Metasploit, theHarvester, TruffleHog ou envio de mensagens é incluída nesta revisão.**
