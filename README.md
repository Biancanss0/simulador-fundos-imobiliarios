# Simulador de Fundos Imobiliários no Excel

Ferramenta em Excel que simula investimentos em fundos imobiliários (FIIs): você informa quanto vai investir por mês e por quantos anos, e a planilha mostra quanto patrimônio vai acumular e quanto vai receber de dividendos todo mês. Ela também projeta cenários de 2 a 30 anos e divide o aporte entre seis tipos de FII conforme o perfil de investidor escolhido numa lista.

Projeto feito para o Desafio de Projeto da DIO, a partir de uma pasta de trabalho em branco, seguindo as aulas do Expert Felipe Aguiar (Felipão).

> ⚠️ Os valores do arquivo (salário de R$ 5.000,00, aporte de R$ 1.000,00, taxa de 0,80% ao mês) são **de exemplo**. Os percentuais por perfil são **didáticos**, não recomendação de investimento.

---

## 📸 A ferramenta funcionando

A mesma simulação (R$ 1.000,00 por mês, 10 anos, 0,80% ao mês) em dois perfis. Trocar o perfil na lista muda a divisão do aporte e o gráfico de pizza; o patrimônio total continua o mesmo.

**Perfil Conservador**

![Simulador no perfil Conservador](prints/01-simulador-perfil-conservador.png)

**Perfil Arrojado**

![Simulador no perfil Arrojado](prints/02-simulador-perfil-arrojado.png)

**Abas de apoio**

![Aba Configurações](prints/03-configuracoes.png)

![Aba Apoio com a chave composta](prints/04-apoio-tabela-de-perfis.png)

---

## 📁 Arquivos

| Arquivo | O que é |
|---|---|
| `simulador-fiis.xlsx` | A ferramenta |
| `prints/01-simulador-perfil-conservador.png` | Simulação completa no perfil Conservador |
| `prints/02-simulador-perfil-arrojado.png` | **A mesma simulação** no perfil Arrojado |
| `prints/03-configuracoes.png` | Aba de configurações e lista de intervalos nomeados |
| `prints/04-apoio-tabela-de-perfis.png` | Tabela de apoio com a chave composta |

A planilha tem três abas:

- **Simulador**: a "tela do aplicativo". Só as células brancas com borda verde são editáveis; as cinzas são calculadas e ficam bloqueadas (proteção de planilha sem senha).
- **Configurações**: salário, rendimento da carteira e o percentual sugerido de aporte (30%).
- **Apoio**: a tabela perfil × tipo de fundo × percentual, consultada pelo PROCV.

---

## ❓ As cinco perguntas e onde cada resposta aparece

| # | Pergunta de negócio | Onde está | Como é obtida |
|---|---|---|---|
| 1 | Quanto investir por mês? | `Simulador!C7` (nome `aporte`) | Você digita |
| 2 | Por quantos anos? | `Simulador!C8` (nome `anos`) | Você digita |
| 3 | Qual a taxa de rendimento mensal? | `Simulador!C9` (nome `taxa_mensal`) | Vem de `Configurações!C7` |
| 4 | Quanto de patrimônio vou acumular? | `Simulador!C10` (nome `patrimonio`) | Função **VF** |
| 5 | Quanto vou receber de dividendos por mês? | `Simulador!C11` (nome `dividendos`) | Patrimônio × taxa mensal |

Com os valores de exemplo (R$ 1.000,00 por mês, 10 anos, 0,80% ao mês):

- **Patrimônio acumulado:** R$ 200.217,47
- **Dividendos por mês:** R$ 1.601,74
- Do patrimônio, R$ 120.000,00 saíram do bolso (aportes) e R$ 80.217,47 vieram dos juros compostos. Essas duas linhas extras ajudam a mostrar o efeito dos juros sobre juros.

---

## 🧮 Como o VF entra nos cálculos

O patrimônio é calculado com:

```
=VF(taxa_mensal; anos*12; -aporte; 0; 0)
```

| Argumento | Valor usado | Por quê |
|---|---|---|
| `taxa` | `taxa_mensal` (0,80%) | A taxa precisa estar **no mesmo período** dos aportes. Como o aporte é mensal, a taxa também é mensal |
| `nper` | `anos*12` | Número de **períodos**, não de anos. 10 anos = 120 meses = 120 aportes |
| `pgto` | `-aporte` | Negativo porque é dinheiro que **sai** do seu bolso. No Excel, o sinal indica o sentido do fluxo de caixa: sem o "menos", o VF devolveria um valor negativo |
| `vp` | `0` | Começamos sem nenhum valor já investido |
| `tipo` | `0` | O aporte é feito no **fim** de cada mês. Com `1`, seria no início, e o resultado ficaria um pouco maior |

**Os dividendos mensais** vêm do patrimônio:

```
=patrimonio * taxa_mensal
```

A lógica: se a carteira rende 0,80% ao mês, um patrimônio de R$ 200.217,47 gera R$ 1.601,74 por mês. É a "renda passiva" que o investidor recebe sem vender as cotas.

**Conferência fora do Excel.** O VF aplica a fórmula da soma de uma série de pagamentos iguais: `aporte × ((1 + i)^n − 1) / i`. Com 1.000 × ((1,008)^120 − 1) / 0,008, o resultado é ≈ 200.217,47, igual ao da planilha.

### Cenários de 2 a 30 anos

A tabela de cenários repete o cálculo para 2, 5, 10, 20 e 30 anos:

```
=VF(taxa_mensal; C18; -aporte; 0; 0)     ← C18 = meses daquele cenário (2 × 12 = 24)
```

Ao arrastar a fórmula para baixo, só a referência dos meses (`C18 → C19 → C20…`) deve mudar. A taxa e o aporte **não** podem mudar. É por isso que o passo a passo usa referências absolutas (`$C$9`, `$C$7`). Aqui elas foram trocadas por **intervalos nomeados**, que são sempre absolutos e ainda deixam a fórmula legível.

| Prazo | Total investido | Patrimônio | Dividendos/mês |
|---|---|---|---|
| 2 anos | R$ 24.000,00 | R$ 26.343,16 | R$ 210,75 |
| 5 anos | R$ 60.000,00 | R$ 76.623,87 | R$ 612,99 |
| 10 anos | R$ 120.000,00 | R$ 200.217,47 | R$ 1.601,74 |
| 20 anos | R$ 240.000,00 | R$ 721.131,22 | R$ 5.769,05 |
| 30 anos | R$ 360.000,00 | R$ 2.076.413,23 | R$ 16.611,31 |

Repare: de 20 para 30 anos, o total investido cresce 50%, mas o patrimônio quase **triplica**. Esse é o efeito dos juros compostos, e mostra por que o prazo pesa tanto no resultado.

---

## 🔎 Como o PROCV entra nos cálculos (chave composta)

A aba **Apoio** tem uma linha para cada combinação de perfil e tipo de fundo (3 perfis × 6 tipos = 18 linhas). O problema: o PROCV procura **um único valor** na primeira coluna, mas nenhuma coluna sozinha identifica a linha certa:

- "Logística" aparece 3 vezes (uma por perfil);
- "Moderado" aparece 6 vezes (uma por tipo).

A solução é criar uma **chave composta** na primeira coluna, juntando os dois textos:

```
Apoio!A5:  =B5&C5      → "ConservadorPapel (recebíveis/CRI)"
```

No Simulador, o PROCV monta a mesma chave e procura:

```
=PROCV(perfil & B27; tab_perfis; 4; FALSO)
```

| Argumento | Valor | Por quê |
|---|---|---|
| valor procurado | `perfil & B27` | Perfil escolhido + tipo daquela linha, ex.: "ArrojadoLogística" |
| matriz | `tab_perfis` (`Apoio!A5:D22`) | A chave precisa estar na **primeira** coluna da matriz |
| coluna | `4` | O percentual é a 4ª coluna da tabela |
| procurar intervalo | `FALSO` | Correspondência **exata**. Com VERDADEIRO, o Excel faria uma busca aproximada e poderia trazer o percentual de outro tipo |

Uma analogia: é como achar uma pessoa numa lista de chamada que tem nomes repetidos. Juntar "nome + turma" cria um identificador único, e aí não há confusão.

Com o percentual em mãos, a planilha calcula quanto de cada valor vai para cada tipo:

```
Aporte no tipo     = aporte * %
Patrimônio no tipo = patrimonio * %
Dividendos no tipo = dividendos * %
```

A lista de perfis (`Simulador!C25`) usa **Validação de Dados** do tipo Lista, com origem `=lista_perfis`. Assim, ninguém digita um perfil que não existe. Se alguém tentar, aparece uma mensagem de erro.

---

## 🏷️ Intervalos nomeados criados

| Nome | Aponta para | Para que serve |
|---|---|---|
| `aporte` | `Simulador!$C$7` | Quanto você investe por mês |
| `anos` | `Simulador!$C$8` | Prazo da simulação em anos |
| `taxa_mensal` | `Simulador!$C$9` | Taxa de rendimento usada nos cálculos |
| `patrimonio` | `Simulador!$C$10` | Resultado do VF |
| `dividendos` | `Simulador!$C$11` | Patrimônio × taxa |
| `total_investido` | `Simulador!$C$13` | Soma dos aportes, sem juros |
| `perfil` | `Simulador!$C$25` | Perfil escolhido na lista |
| `salario` | `Configurações!$C$6` | Salário mensal de exemplo |
| `rendimento_carteira` | `Configurações!$C$7` | Rendimento mensal da carteira |
| `perc_sugestao` | `Configurações!$C$8` | Percentual do salário sugerido (30%) |
| `sugestao_aporte` | `Configurações!$C$9` | Salário × 30% |
| `lista_perfis` | `Apoio!$G$5:$G$7` | Itens da lista suspensa |
| `tab_perfis` | `Apoio!$A$5:$D$22` | Tabela consultada pelo PROCV |

**Por que usar nomes?** Compare `=VF($C$9;$C$8*12;-$C$7)` com `=VF(taxa_mensal;anos*12;-aporte)`. A segunda se lê como uma frase. Além disso, se uma célula mudar de lugar, o nome acompanha, e nenhuma fórmula quebra. A lista completa também aparece dentro da própria planilha, na aba Configurações, para quem abrir o arquivo.

---

## 📊 Percentuais de cada perfil e de onde vieram

| Tipo de FII | Conservador | Moderado | Arrojado |
|---|---|---|---|
| Papel (recebíveis/CRI) | 40% | 25% | 15% |
| Logística | 20% | 20% | 20% |
| Lajes corporativas | 10% | 15% | 20% |
| Shoppings | 10% | 15% | 20% |
| Fundos de fundos (FoF) | 15% | 15% | 5% |
| Desenvolvimento | 5% | 10% | 20% |
| **Total** | **100%** | **100%** | **100%** |

**De onde vieram:** são percentuais **meus, didáticos**, montados com uma lógica de risco. O desafio permite usar outros valores, desde que cada perfil some 100%.

- **Papel (CRI):** a renda costuma acompanhar inflação ou CDI, e a cota oscila menos. Por isso pesa mais no Conservador.
- **Fundos de fundos:** já são diversificados por natureza. Ajudam quem prefere menos esforço de escolha, então pesam mais nos perfis Conservador e Moderado.
- **Lajes corporativas e shoppings:** "tijolo" que depende de ocupação e da economia. Peso maior conforme o perfil aceita mais risco.
- **Logística:** fica estável em 20% nos três perfis, como uma "base" da carteira.
- **Desenvolvimento:** constrói o imóvel para vender ou alugar depois. Pode render mais, mas tem mais risco de obra e de prazo. Por isso só ganha peso no Arrojado.

A aba Apoio confere a soma de cada perfil com `SOMASE`, e o Simulador mostra "✔ O perfil soma 100%" abaixo da tabela.

---

## ✨ O que mudei em relação à ferramenta do Expert

Implementei os cinco passos das aulas (tela, VF, cenários, configurações com nomes, divisão por perfil com PROCV) e acrescentei:

1. **Gráfico de pizza** da divisão do aporte, que muda junto quando o perfil é trocado na lista.
2. **Segunda simulação com a sugestão de 30% do salário**: ao lado das cinco perguntas, a planilha mostra patrimônio e dividendos usando o aporte sugerido no lugar do aporte informado. A tabela de cenários ganhou duas colunas com essa simulação.
3. **Total investido × juros**: duas linhas que separam quanto saiu do bolso e quanto veio dos juros compostos.
4. **Divisão completa por tipo**: além do aporte mensal, mostra o patrimônio e os dividendos de cada tipo de fundo.
5. **Conferência automática** de que o perfil soma 100%, na aba Apoio e no Simulador.
6. **Proteção da planilha** (sem senha): as células cinza não podem ser editadas por engano; só as brancas ficam liberadas.
7. **Visual de aplicativo**: sem linhas de grade e **sem títulos de linha e coluna** nas abas Simulador e Configurações. A barra de fórmulas e as guias são configurações do Excel, não do arquivo. Para escondê-las na apresentação, use Exibir → desmarcar *Barra de Fórmulas*, e Arquivo → Opções → Avançado → desmarcar *Mostrar guias de planilha*.
8. Seis tipos de FII e percentuais próprios, explicados acima.

---

## ▶️ Como usar

1. Abra `simulador-fiis.xlsx`.
2. Na aba **Simulador**, preencha o **aporte** e o **prazo**.
3. Escolha o **perfil** na lista suspensa.
4. Se quiser, ajuste salário e rendimento na aba **Configurações**.

Para mudar a estrutura (cores, layout), desproteja a planilha em Revisão → Desproteger Planilha. Não há senha.

---

## ⚠️ Limitações

- A taxa é **constante** ao longo do tempo. Na vida real, os dividendos de FIIs variam mês a mês.
- O cálculo supõe que **todos os dividendos são reinvestidos** até o fim do prazo.
- Não considera inflação, oscilação do preço das cotas nem custos de corretagem.
- Não considera impostos.

Este projeto tem fins educacionais e **não é recomendação de investimento**.
