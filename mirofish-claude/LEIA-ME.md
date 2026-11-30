# MiroFish com Claude (Anthropic)

O [MiroFish](https://github.com/666ghj/MiroFish) conversa com IA no formato da OpenAI. A Anthropic aceita esse formato em `https://api.anthropic.com/v1/`, mas com três diferenças que quebram o MiroFish original:

| O MiroFish envia | A Anthropic responde | O patch faz |
|---|---|---|
| `temperature` 0,3 a 0,7 | erro 400 nos modelos Claude 4.7 em diante | não envia `temperature` para modelos `claude-*` |
| `response_format: json_object` | erro 400 (só aceita `json_schema` estrito) | não envia o campo; os prompts já pedem JSON e o MiroFish limpa a resposta |
| sem `max_tokens` em algumas chamadas | o campo é obrigatório | usa 16000 quando não vier |

O patch mexe num arquivo só (`backend/app/utils/openai_chat_compat.py`) e só muda alguma coisa quando o nome do modelo começa com `claude`. Para Qwen, GPT etc., o comportamento continua igual. A parte da simulação (OASIS/camel-ai) não precisou de ajuste, porque não manda `temperature` por padrão.

Testado no commit `7657031` do MiroFish (arquivo `.commit-testado`).

## Instalação (Mac ou Linux)

Requisitos: Node 18+, Python 3.11 ou 3.12, e o [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/666ghj/MiroFish.git
cd MiroFish
git apply /caminho/para/mirofish-claude/claude-compat.patch
cp /caminho/para/mirofish-claude/.env.example .env
# edite o .env e coloque as duas chaves
npm run setup:all
npm run dev
```

Abra `http://localhost:3000`.

> Com Docker, a imagem pronta (`ghcr.io/666ghj/mirofish`) **não tem o patch**. Use a instalação acima ou monte a imagem a partir do código com o patch aplicado (`docker build -t mirofish-claude .`).

## Chaves

- **Anthropic:** platform.claude.com, em Settings, depois API keys.
- **Zep:** app.getzep.com (o plano grátis dá para testes).

## Custo

Cada simulação faz milhares de chamadas ao modelo. Comece com menos de 40 rodadas e acompanhe o gasto no painel da Anthropic antes de rodar simulações grandes. Para baratear, troque `LLM_MODEL_NAME` por `claude-sonnet-5-5` ou `claude-haiku-5-5`.

## Limitações

- A camada compatível com OpenAI não tem cache de prompt. Usar o SDK nativo da Anthropic sairia mais barato em simulações longas, mas isso exige reescrever o cliente de IA do MiroFish.
- A Anthropic descreve essa camada como feita para testes, não para produção. Para uso interno funciona; para um produto, valeria migrar para o SDK nativo.
