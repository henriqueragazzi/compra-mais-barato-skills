# Compra Mais Barato — skills de compra para assistentes de IA

Cinco skills só de instruções (sem chave, sem cadastro, sem script) que ensinam o seu assistente a ajudar você a comprar no Brasil com preço de hoje da Shopee, usando o catálogo do [Compra Mais Barato](https://compramaisbarato.com.br/).

> Nome do repositório provisório: `henriqueragazzi/compra-mais-barato-skills`. Se o endereço final mudar, os comandos abaixo mudam junto.

## As skills

| Skill | Para quê |
|---|---|
| `compra-mais-barato` | Escolher um produto até um orçamento, comparar A ou B, achar onde está mais barato |
| `compra-mais-barato-presente` | Ideias de presente por perfil de quem recebe e valor máximo |
| `compra-mais-barato-conjunto` | Montar um conjunto (home office, enxoval, setup...) dentro de um teto total |
| `compra-mais-barato-vigia-preco` | Vigiar um produto e avisar quando o preço cair até o seu alvo |
| `compra-mais-barato-decisao` | Comparar os finalistas lado a lado num resumo de decisão |

## Como instalar

**Claude Code (plugin: skills + conector de uma vez)**

```
/plugin marketplace add henriqueragazzi/compra-mais-barato-skills
/plugin install compra-mais-barato@compra-mais-barato
```

**Qualquer agente compatível com Agent Skills**

```
npx skills add henriqueragazzi/compra-mais-barato-skills
```

**Gemini CLI (extensão: skills + conector)**

```
gemini extensions install https://github.com/henriqueragazzi/compra-mais-barato-skills
```

**Manual:** copie as pastas de `skills/` para a pasta de skills do seu agente e ligue o conector abaixo.

## O conector

As skills funcionam melhor com o conector **Achados CMB** ligado — servidor MCP público, gratuito, sem login nem chave:

```
https://app.compramaisbarato.com.br/mcp
```

Ele oferece `buscar_produtos` (busca na Shopee Brasil por descrição e orçamento) e `guias_de_compra`. Sem o conector, as skills usam a busca em texto simples do site. Passo a passo para cada assistente: https://compramaisbarato.com.br/conectar/

## Como o Compra Mais Barato ganha dinheiro

Os links para a loja são links de afiliado: se você comprar, o Compra Mais Barato pode receber uma comissão da Shopee, e o preço para você é o mesmo. As skills mandam o assistente divulgar isso e nunca inventar preço, nota ou vendas — preço mostrado é o preço do dia, e o valor final é o da loja no momento da compra.

---

# Compra Mais Barato — shopping skills for AI assistants (English)

Five instruction-only skills (no key, no sign-up, no scripts) that teach your assistant to help you shop in Brazil with today's Shopee prices, powered by the [Compra Mais Barato](https://compramaisbarato.com.br/) catalog. The skills themselves are written in Portuguese, matching the people and products they serve.

> Provisional repository name: `henriqueragazzi/compra-mais-barato-skills`. If the final address changes, the commands below change with it.

## The skills

| Skill | What it does |
|---|---|
| `compra-mais-barato` | Pick a product within a budget, compare A vs B, find where it's cheaper |
| `compra-mais-barato-presente` | Gift ideas by recipient profile and maximum budget |
| `compra-mais-barato-conjunto` | Build a whole set (home office, nursery, setup...) inside one total budget |
| `compra-mais-barato-vigia-preco` | Watch a product and flag when its price drops to your target |
| `compra-mais-barato-decisao` | Compare finalists side by side in a decision summary |

## Install

**Claude Code (plugin: skills + connector in one step)**

```
/plugin marketplace add henriqueragazzi/compra-mais-barato-skills
/plugin install compra-mais-barato@compra-mais-barato
```

**Any Agent Skills-compatible agent**

```
npx skills add henriqueragazzi/compra-mais-barato-skills
```

**Gemini CLI (extension: skills + connector)**

```
gemini extensions install https://github.com/henriqueragazzi/compra-mais-barato-skills
```

**Manual:** copy the folders under `skills/` into your agent's skills directory and connect the MCP server below.

## The connector

The skills work best with the **Achados CMB** connector — a public MCP server, free, no login or key:

```
https://app.compramaisbarato.com.br/mcp
```

It provides `buscar_produtos` (Shopee Brazil search by description and budget) and `guias_de_compra`. Without it, the skills fall back to the site's plain-text search. Setup steps per assistant: https://compramaisbarato.com.br/conectar/

## How Compra Mais Barato makes money

Store links are affiliate links: if you buy, Compra Mais Barato may earn a commission from Shopee, at no extra cost to you. The skills instruct the assistant to disclose this and to never invent prices, ratings or sales counts — shown prices are today's prices, and the final amount is the store's at checkout.
