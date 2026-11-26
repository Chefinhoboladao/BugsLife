# Desafio Git: Código Quebrado

Repositório de treino para a Unidade Curricular 2 do curso Técnico em Desenvolvimento de Sistemas.

Os projetos deste repositório são miniaplicações em HTML e JavaScript com bugs propositais. A ideia é praticar o fluxo de trabalho com Git:

1. Clonar o repositório.
2. Escolher ou receber tickets.
3. Criar uma branch para cada correção.
4. Corrigir o bug indicado.
5. Fazer commit da correção.
6. Voltar para `main`.
7. Criar outra branch para o próximo ticket.
8. Fazer push das branches para o GitHub.

## Fluxo sugerido

```bash
git clone <url-do-repositorio>
cd <nome-do-repositorio>
git switch -c fix/nome-do-ticket
```

Depois de corrigir:

```bash
git add .
git commit -m "Corrige nome do ticket"
git push -u origin fix/nome-do-ticket
git switch main
```

## Projetos

- `01-cinema`
- `02-revenda`
- `03-restaurante`
- `04-farmacia`
- `05-lanhouse`
- `06-supermercado`
- `07-media-aluno`
- `08-temperatura`
- `09-medidas`
- `10-adivinhacao`
- `11-imc`
- `12-caixa-eletronico`
- `13-desconto-loja`
- `14-tabuada`
- `15-juros-simples`
- `16-par-ou-impar`

Cada projeto foi proposto com 2 bugs intencionais, totalizando 32 tickets.

## Correções aplicadas

Repositório original: [haroldocurti/BugsLife](https://github.com/haroldocurti/BugsLife). As correções foram feitas com apoio de IA. A regra da revenda (50% de entrada) é uma suposição, pois o gabarito não faz parte do repositório.

| App | Correção |
| --- | --- |
| [Cinema](01-cinema/index.html) | Minutos restantes com `%`; resultado no `h3` |
| [Revenda](02-revenda/index.html) | Entrada de 50% e saldo em 12 parcelas |
| [Restaurante por quilo](03-restaurante/index.html) | Gramas convertidas em kg; resultado no `h3` |
| [Farmácia](04-farmacia/index.html) | Leva 2 e ganha o desconto dos centavos |
| [Lan house](05-lanhouse/index.html) | Cobra cada período iniciado; mostra o valor total |
| [Supermercado](06-supermercado/index.html) | Total de 2,5 unidades; mensagem no `h4` |
| [Média do aluno](07-media-aluno/index.html) | Parênteses na média; 7 aprova |
| [Temperatura](08-temperatura/index.html) | Aceita decimais; fórmula usa `+ 32` |
| [Medidas](09-medidas/index.html) | Centímetros `× 100`; saídas na ordem certa |
| [Adivinhação](10-adivinhacao/index.html) | Sorteio de 1 a 10; compara com a variável |
| [IMC](11-imc/index.html) | Altura ao quadrado; faixa normal abaixo de 25 |
| [Caixa eletrônico](12-caixa-eletronico/index.html) | Notas inteiras calculadas sobre o resto |
| [Desconto](13-desconto-loja/index.html) | Percentual dividido por 100 e subtraído do preço |
| [Tabuada](14-tabuada/index.html) | De 1 a 10, sem acumular resultados antigos |
| [Juros simples](15-juros-simples/index.html) | Taxa dividida por 100; juros somados uma vez |
| [Par ou ímpar](16-par-ou-impar/index.html) | Condição correta; dobro numérico |
