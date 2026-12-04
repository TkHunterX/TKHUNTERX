## Projetos

### Peteco: controle financeiro pessoal com assistente

Um assistente de finanças pessoais que você usa direto no Telegram, com um painel web para acompanhar tudo. Em vez de planilhas, o registro é feito em uma frase, e o assistente organiza o resto.

**O que ele faz**
- Registro de gastos e receitas em linguagem simples, como "gastei 50 no mercado".
- Contas a pagar, gastos fixos que se repetem todo mês e saldo com extrato.
- Compartilhamento de gastos com outra pessoa, com controle de quais itens ela pode ver.
- Um assistente que responde perguntas sobre as suas finanças usando os seus próprios dados.

**Como foi pensado**
- O mesmo conjunto de comandos funciona no bot do Telegram e no painel web, então uma regra só precisa ser escrita uma vez.
- Os dados de cada usuário ficam separados, e a tela de cada um mostra só o que ele tem direito a ver.
- As informações pessoais seguem a LGPD, com consentimento explícito e a possibilidade de o usuário apagar os dados.

**Stack:** Python (bot) e PHP com MySQL (painel).

Exemplo ilustrativo de como o bot interpreta uma mensagem:

```python
import re

PADRAO = re.compile(r"^(?:gastei|paguei)\s+(\d+(?:[.,]\d{1,2})?)\s+(.+)$", re.IGNORECASE)

def interpretar_gasto(texto: str):
    """Transforma 'gastei 50 mercado' em (50.0, 'mercado')."""
    casa = PADRAO.match(texto.strip())
    if not casa:
        return None
    valor = float(casa.group(1).replace(",", "."))
    return valor, casa.group(2).strip()

print(interpretar_gasto("gastei 50 mercado"))  # (50.0, 'mercado')
```
