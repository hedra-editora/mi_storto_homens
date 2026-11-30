# *Não havia mais homens* (mi_storto_homens) — revisão de fechamento

**Estado em 5 ago. 2026:** dezesseis emendas aplicadas e **staged** (só os
`.tex`; o commit é do Luan). Compila igual ao `HEAD` — 104 pp, zero
`Missing character`, os mesmos 14 overfull/underfull.

Livro bilíngue karitiana/português, com quatro narrativas em transcrição
versificada. A varredura mecânica não achou nada: nenhum espaço comido,
travessão quebrado, chave aberta ou grafia pré-Acordo. **Tudo o que entrou saiu
da leitura da prosa** — o paratexto e os resumos em itálico que abrem cada
narrativa.

---

## 1. Emendas aplicadas (staged)

### Nome trocado

| # | Onde | O quê |
|---|------|-------|
| 1.1 | `TEXTO.tex:1555` | "o material foi editado por Luciana Storto e **Ivan Karitiana**" → "**Ivan Rocha**". Não existe Ivan Karitiana: os colaboradores karitiana nomeados no livro são Nelson, João, Luiz, Inácio e Valdomiro. **Ivan Rocha** é o linguista, e aparece assim nos créditos, na nota da organizadora, no "Como foi feito" e na nota da quarta narrativa — quatro vezes contra esta |

### Concordância e sintaxe

| # | Onde | Antes → depois |
|---|------|----------------|
| 1.2 | `TEXTO.tex:3436` | "A reunião dessas pessoas … **e** a realização de casamentos entre elas **foi fundamental**" → "**foram fundamentais**". Sujeito composto antes do verbo |
| 1.3 | `FEITO.tex:12` | "os erros, hesitações e repetições não intencionais, naturais da fala **ocorridas**" → "da fala**,** **ocorridos**". O particípio se refere aos três núcleos, de gêneros mistos; e faltava a vírgula |
| 1.4 | `TEXTO.tex:3436` | "…que ele vivenciou quando era jovem**:** a reunião de dois grupos locais, que até então eram autônomos**:** os Joari…" → o segundo dois-pontos virou **travessão**. Eram dois na mesma frase |
| 1.5 | `TEXTO.tex:398` | "para que fossem sepultadas junto com seus objetos**\_e decidiu** que" → "objetos**,** e decidiu". Sem a vírgula, lê-se "sepultadas junto com seus objetos e decidiu" |

### Terminologia e norma da casa

| # | Onde | Antes → depois |
|---|------|----------------|
| 1.6 | `TEXTO.tex:3436` | "na atual aldeia central da **Área** Indígena Karitiana" → "**Terra** Indígena Karitiana", que é o termo oficial e o que o livro usa nas outras duas ocorrências (`NOTA.tex:8`, `PRETAS.tex:3`) |
| 1.7 | `FEITO.tex:10` | "ela gravou, **neste** e nos cinco anos seguintes" → "**nesse**" |
| 1.8 | `FEITO.tex:12` | "**Este** foi um modo de manter o conteúdo" → "**Esse**" |
| 1.9 | `FEITO.tex:21` | "para o português; **neste** caso" → "**nesse** caso" |
| 1.10 | `TEXTO.tex:1558` | "adquirir **esta** característica" → "**essa**" |
| 1.11 | `NOTA.tex:6` | "declínio populacional**\_**chegando a apenas 64 pessoas" → "populacional**,** chegando" |
| 1.12 | `NOTA.tex:8` | "moram nas cidades rondonienses de Porto Velho, a capital, e **em** Cacoal" → "e Cacoal". O "nas cidades de" já rege os dois |

As quatro trocas de demonstrativo (1.7-1.10) aplicam a regra do eixo 7: referência
a algo **já dito** pede *esse/nesse*. **Mantive** os casos de autorreferência
("esta publicação", "este volume"), de dêixis ("nesta" versão contra "naquela")
e o par correlato "Esta última descobriu…", que a própria regra excetua.

### Pontuação dentro do itálico

| # | Onde | O quê |
|---|------|-------|
| 1.13-1.16 | `TEXTO.tex:1706, 2246, 3927, 3933, 3935` | `\emph{sojoty,}`, `\emph{teõwãt,}` e os três nomes científicos (`\emph{Didelphis virginiana.}`, `\emph{Eira barbara.}`, `\emph{Nasua nasua.}`) → pontuação para fora da chave |

---

## 2. Decisões pendentes

**a. `TEXTO.tex:25` e `:1556` — "Uma primeira transcrição, glosagem e tradução
… foi publicada".** Sujeito composto com artigo único ("**Uma** primeira
transcrição, glosagem e tradução"), o que autoriza ler o conjunto como uma coisa
só e manter o singular. Não mexi, mas as duas frases têm a mesma forma e valeria
decidir junto — sobretudo porque a 1.2 acima, de estrutura parecida, foi para o
plural. A diferença é o artigo: lá são "**A** reunião … e **a** realização", dois
sintagmas plenos.

**b. `INPUTS.tex:41` — `\input{Y-publicidade}` está comentado**, e nos outros
livros ele entra. Mesma situação do `mi_trans_noite`. Descomentar muda a
paginação (hoje 104 pp).

**c. `KARITIANA.tex:37` — `\textit{ã--ã}`** compõe meia-risca no meio da
interjeição. Se era hífen, é `ã-ã`. Mesmo caso do `taka--da` do tatu.

**d. `KARITIANA.tex:38` — um `\\` solto** depois do `\end{tabular}` das
consoantes, que a tabela das vogais (l. 14) não tem.

**e. Demonstrativos anafóricos no resto da coleção.** Apliquei a regra **só neste
livro**, que é o que eu estava revisando. Uma varredura rápida achou **53**
ocorrências de "este/esta/isto" no paratexto dos dez — a maioria será
autorreferência legítima ("este livro"), mas não triei uma a uma. Se quiser a
coleção uniforme, é uma passada à parte.

---

## 3. Falsos alarmes — não "corrija"

- **As seções do "O ritual de iniciação masculina" pareciam pular de ii para
  iv.** Não pulam: a `\section{iii}` está lá, só com um espaço na frente, o que
  escondeu dela a minha varredura. **O PDF confirma i, ii, iii, iv, v, vi** nos
  dois capítulos que usam seções (p. 47-57 e 59-68).
- **`TEXTO.tex:25` — "Revista Linguíʃtica"** com o `ʃ` do AFI. Já registrado no
  `REIMPRESSAO-MI.md` como falso alarme: é a grafia do nome da revista, e uma
  correção anterior foi revertida.
- **"O Lua"** com artigo masculino. É de propósito: Oti é personagem masculino
  ("O Lua era homem, também", l. 407), e a falsa folha de rosto diz "A história
  de Oti, o Lua".
- **PRETAS.tex:1 — "quatro narrativas".** Conferido: são quatro (Sol, Lua, Osiip,
  reunião dos grupos), com as falsas folhas de rosto numeradas PRIMEIRA a QUARTA
  HISTÓRIA, e a atribuição dos narradores bate com o "Como foi feito".
- **NOTA.tex:8 — "sete aldeias, sendo cinco … e duas fora dela".** 5 + 2 = 7.
  Fecha.
- **"64 pessoas" e "397 pessoas"** em algarismo — dentro da norma da casa.
- **Os `%\item` comentados** ao longo do `TEXTO.tex` são o resíduo da versão em
  `enumerate` da transcrição, mantidos de propósito ao lado do `linenumbers`.
