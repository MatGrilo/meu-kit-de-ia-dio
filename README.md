## Minha Entrega

### Minha Tarefa Real

Escolhi a preparação da reunião de acompanhamento do TCC com o orientador. Ela se repete a cada ciclo de entrega, sempre pede o mesmo esforço (reunir o que avancei, listar o que travou, montar perguntas objetivas) e eu costumava começar do zero toda vez. Vale a pena porque o formato é estável e o conteúdo muda, o que combina com um modelo reaproveitável.

Para testar sem expor nada do meu trabalho, rodei os atalhos com um cenário hipotético: os números e as situações abaixo são inventados e servem só para validar o modelo.

### Meus Atalhos

Adaptei dois modelos da pasta `02-templates`: o **Bom Prompt** (contexto, instrução, objetivo e formato) e o **Pesquisa e Decisão**. O que ficou fixo: a estrutura, o tom e o formato de saída. O que muda a cada uso: o que foi feito desde a última reunião, as dúvidas e o prazo. Abaixo, cada atalho já vem preenchido com o cenário fictício, pronto para colar e rodar.

**Atalho 1: pauta da reunião com o orientador (Bom Prompt)**

```
CONTEXTO
Sou estudante de Engenharia Elétrica e escrevo um TCC sobre geração
distribuída fotovoltaica e fluxo reverso de potência. Tenho reunião de
acompanhamento com meu orientador na quinta-feira desta semana.
Desde a última reunião, duas semanas atrás:
- Fiz: revisão bibliográfica de 12 artigos sobre fluxo reverso;
  modelagem de um alimentador fictício de 13,8 kV com 8 barras;
  simulação de um dia com 30% de penetração fotovoltaica.
- Travei em: a tensão na barra final passou do limite superior nas
  horas de maior geração e não sei se é erro do meu modelo ou um
  efeito real; não decidi se uso curva de carga típica ou medida.
- Prazo da próxima entrega: daqui a duas semanas, o capítulo de
  metodologia.

INSTRUÇÃO
Monte a pauta da reunião: o que apresentar, em que ordem, e até 5
perguntas objetivas para o orientador, da mais urgente para a menos.

OBJETIVO
Sair da reunião com decisões claras sobre o que falta e com o próximo
passo definido para cada ponto que travou.

FORMATO
Pauta em tópicos curtos, no máximo uma página. Separe "fato (o que eu
fiz)" de "sugestão (o que você recomenda)". Não invente resultados que
eu não informei.
```

**Atalho 2: decidir entre alternativas técnicas (Pesquisa e Decisão)**

```
PERGUNTA
No meu cenário fictício de TCC, devo usar curva de carga típica ou
curva de carga medida para simular o fluxo reverso no alimentador?

PESQUISA
Como a literatura recente sobre geração distribuída fotovoltaica trata
a escolha da curva de carga em estudos de fluxo reverso e sobretensão
em alimentadores de distribuição.

FONTES E EVIDÊNCIAS
Liste as fontes de cada afirmação e aponte onde elas divergem. Marque
claramente o que é fato encontrado e o que é sugestão sua.

CRITÉRIOS
O que importa para mim:
- Aderência à realidade de um alimentador urbano
- Disponibilidade dos dados dentro do prazo de duas semanas
- Facilidade de justificar a escolha na banca

COMPARAÇÃO
Compare as duas alternativas nos critérios acima, em tabela curta.

DECISÃO
Não decida por mim. Termine com os prós e contras de cada caminho; a
decisão final é minha.
```

**Teste dos atalhos**

Rodei os dois atalhos em uma conversa com a IA, usando o cenário fictício.

![Atalho 1: o prompt colado e o início da pauta](prints/01-atalho1-prompt-e-inicio-da-pauta.png)

![Atalho 2: o prompt de pesquisa e o início da resposta com fontes](prints/02-atalho2-pesquisa.png)

O que observei:

- **Atalho 1.** A pauta saiu em tabela, com tópico, tempo e tipo (fato ou sugestão). A IA sugeriu 30 minutos de duração, algo que eu não tinha informado.
- **Atalho 2.** A IA pesquisou na web, separou o que era fato encontrado do que era sugestão, apontou onde as fontes divergem e listou as lacunas. Ela também avisou que leu trechos de resultados de busca e não os artigos inteiros, e que a fonte do limite de tensão do PRODIST é de 2015 e precisa ser confirmada na revisão vigente.
- **Limite "decisão é minha".** Na pauta anterior a IA tinha sugerido a curva típica como base. Na pesquisa, ela retirou essa sugestão e apresentou os dois caminhos com prós e contras, sem decidir por mim.
- **O que fica fixo e o que muda.** Fixo: a estrutura, a separação entre fato e sugestão e o pedido para não inventar resultado. Muda a cada uso: o que fiz, onde travei e o prazo.

### Minha Delegação

```
OBJETIVO
Preparar a pauta da minha reunião de acompanhamento do TCC com o
orientador, pronta para eu revisar e usar.

CONTEXTO
TCC de Engenharia Elétrica sobre geração distribuída fotovoltaica e
fluxo reverso de potência. A reunião é na quinta-feira desta semana.
Desde a última, duas semanas atrás, eu fiz: revisão de 12 artigos,
modelagem de um alimentador fictício de 13,8 kV com 8 barras e
simulação de um dia com 30% de penetração fotovoltaica. Travei em dois
pontos: a tensão na barra final passou do limite nas horas de maior
geração (não sei se é erro do modelo ou efeito real) e não decidi entre
curva de carga típica ou medida. A próxima entrega, o capítulo de
metodologia, é daqui a duas semanas. Os dados deste pedido são
fictícios, criados para este teste.

RECURSOS
Só as informações que estão neste pedido. Pode pesquisar na web
referências públicas, citando a fonte de cada uma.

LIMITES
Não envia mensagem nem e-mail para ninguém. Não cria, altera nem apaga
compromissos no calendário. Não inventa resultado nem referência que eu
não tenha informado ou que não tenha fonte. Qualquer ação fora de
preparar o texto espera a minha aprovação.

SUCESSO
Uma pauta de até uma página, com o que apresentar em ordem, até 5
perguntas objetivas e a separação entre fatos e sugestões. Cada fato
bate com o que eu informei neste pedido.

Antes de começar, mostre como pretende realizar essa tarefa.
```

### O Plano da IA

Pedi o plano antes de a IA começar, como manda a última linha da delegação. Ela respondeu com um ponto de partida (reaproveitar a pauta e a pesquisa já feitas), cinco passos e a lista de limites que ia respeitar. Os cinco passos: fixar só os fatos que informei, corrigir a versão anterior que sugeria a curva típica, montar a pauta em uma página, pesquisar só o que sustenta as sugestões (com fonte, ou marcado como "a confirmar") e conferir antes de entregar. Os limites: não enviar mensagem nem e-mail, não mexer no calendário, não criar nem alterar arquivos fora da conversa e esperar a minha aprovação para qualquer ação além do texto.

![Plano que a IA apresentou antes de começar](prints/04-plano-da-ia.png)

Li o plano e comparei com os limites da delegação. Ajuste que fiz antes de a IA começar: nenhum, o plano já respeitava os limites.

### O Resultado

A IA entregou a pauta final e a pesquisa sobre curva de carga típica ou medida, reunidas em um arquivo: tabela de tópicos com tempo, fatos, sugestões, cinco perguntas ao orientador (cada uma com o próximo passo esperado), um campo de registro para preencher durante a reunião e a comparação nos meus três critérios, com a lista de fontes.

![Início da pauta final entregue pela IA](prints/03-resultado-pauta-final.png)

Como conferi antes de usar:

- **Fatos contra o meu pedido.** Comparei cada fato da pauta com o que informei: 12 artigos, alimentador de 13,8 kV com 8 barras, um dia com 30% de penetração fotovoltaica, a sobretensão na barra final, a dúvida entre curva típica e medida e a entrega em duas semanas. Tudo batia e nenhum resultado numérico apareceu do nada. O que a IA propôs por conta própria (duração de 30 minutos, testes de verificação do modelo) veio marcado como suposição ou sugestão.
- **Correção anunciada no plano.** A versão final traz a curva de carga como pergunta ao orientador, com os dois caminhos e seus prós e contras, sem recomendar nenhum. A decisão ficou comigo, como o limite pedia.
- **Fontes e valores.** A própria IA avisou que leu trechos de resultados de busca e não os artigos inteiros, e que a fonte do limite de tensão do PRODIST é de 2015. Por isso não vou citar nada na banca sem abrir a fonte original e confirmar o valor na revisão vigente do Módulo 8.
- **Alcance da pesquisa.** A maioria das fontes é de baixa tensão, e o alimentador é de 13,8 kV. O texto reconhece isso como extrapolação minha, e eu mantive essa ressalva.

### Como Foi para Você

Antes, preparar a reunião com o orientador era começar do zero a cada ciclo: juntar o que eu fiz, lembrar onde travei e tentar transformar tudo em perguntas na última hora. Agora eu entro com um modelo que já separa o que é fato do que é sugestão, e a conversa com a IA vira uma segunda leitura crítica do meu próprio trabalho.

O que mais mudou foi a forma de pedir. Quando o pedido tem contexto, formato e limites claros (não decidir por mim, não inventar resultado, não mexer em nada fora do texto), a resposta sai mais fácil de conferir. Pedir o plano antes ajudou: a IA já anunciou que ia corrigir a própria versão anterior, que passava do limite ao sugerir a curva típica, e eu pude conferir isso no resultado. Na pesquisa, ela apontou sozinha as próprias lacunas (leu só trechos das fontes, e a referência do limite de tensão era antiga), o que me diz exatamente o que preciso abrir e confirmar antes de citar na banca. Também passei a chegar com diagnóstico em vez de só dúvida, porque a pauta trouxe testes para rodar antes da reunião, como simular o mesmo dia sem geração fotovoltaica.

Daqui para a frente, a IA prepara e eu decido o que vai para a reunião. Próximo passo: transformar o Atalho 1 numa skill, como a Skill Preparador de Reuniões do kit.
