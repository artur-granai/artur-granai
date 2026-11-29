# 👨🏻‍💻 Artur Granai

<p align="center">
  <em>Operações · Infraestrutura · Segurança · Software</em>
</p>

---

## 📌 Quem sou

Sou o **Artur Granai**. Há mais de 15 anos trabalho com **segurança eletrônica e
infraestrutura** em ambientes de missão crítica, como subestações de energia,
usinas e centrais de monitoramento. Hoje sou **supervisor técnico** e curso
**Ciência da Computação** na FMU.

A virada veio com um acidente de trabalho. Foi um período difícil, que me fez
repensar a profissão e a carreira: em vez de parar, decidi me reinventar e
transformar a experiência de campo em software. O acidente não teve nada de
bom; o que ficou foi a decisão de não desistir.

Do lado da operação, aprendi a olhar para um sistema e enxergar como ele
funciona, onde estão os gargalos e o que dá para padronizar. É esse olhar que
eu levo para o software: **todo evento deixa rastro, todo acesso é controlado e
todo cenário tem plano.** Cada cenário nasce com a probabilidade estimada, a
criticidade definida e planos de ação de primeiro e de segundo nível, que
escalam conforme o evento evolui. Cada ação fica registrada, cada cliente fica
isolado e a segurança nasce no desenho, não depois.

Hoje, o foco é o **Iuras**, uma plataforma de gestão de escritórios de advocacia
que lê todo dia o diário oficial dos 93 tribunais, cerca de **1,3 milhão de
publicações**, e entrega cada uma ao seu responsável, organizada e pronta para
agir.

---

## 🗺️ A trajetória

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/timeline-dark.svg">
    <img src="assets/timeline-light.svg" alt="A trajetória: o site comercial em 2024, o HelloJob em janeiro de 2025, o Storral em julho de 2025, o Cortex em janeiro de 2026, a Verda em fevereiro de 2026, o Spoyler em agosto de 2026 e o Iuras em novembro de 2026; a seguir, a primeira versão estável do Iuras." width="860">
  </picture>
</p>

|                | 🛡️ Storral | 🧠 Cortex | 🌿 Verda | ⚡ Spoyler | ⚖️ Iuras |
| :------------- | :--------: | :-------: | :------: | :--------: | :------: |
| **Situação**   | ❄️ congelado | ⚙️ em uso | ❄️ congelado | ❄️ congelado | 🟢 em desenvolvimento |
| **ODS da ONU** | 8 e 10 | 9 | 3 | 8 | 16 |
| **A barreira** | fabricar em escala | — | o teste em campo | a entrega de terceiros | — |

---

## 🔧 Áreas de foco

- Segurança eletrônica: CFTV, controle de acesso, alarmes e centrais de monitoramento  
- Redes e infraestrutura IP  
- Monitoramento, observabilidade e resposta a eventos  
- Integração entre as camadas física e lógica  
- Arquitetura SaaS com vários clientes: isolamento dos dados, auditoria e governança de acesso  
- Entrega segura de software: integração contínua, varredura de segredos e cópias de segurança testadas  

---

## 🛠️ Tecnologias

- **Linguagens:** Go, TypeScript, SQL, Python (tratamento de dados), C / C++ (baixo nível / embarcado), Java, JavaScript  
- **Back-end:** serviços em Go, APIs REST com contratos OpenAPI, PostgreSQL, Redis, armazenamento compatível com S3, Node.js, Express.js  
- **Front-end:** Next.js, React  
- **Embarcados:** microcontroladores STM32 e ESP32, firmware, buffers de memória e registradores de hardware, sensores e atuadores em campo, MQTT com TLS  
- **Infraestrutura:** redes LAN/VLAN, PoE, QoS e VPN, fibra óptica, servidores Windows e Linux, plataformas de CFTV, alarme e controle de acesso de vários fabricantes  
- **Entrega e operação:** Docker, GitHub Actions, cópias de segurança criptografadas com teste de restauração  
- **Ambiente:** Linux, WSL 2, Git, Visual Studio Code, desenvolvimento assistido por IA  

---

## 🚀 Projetos

Cada projeto nasceu num semestre da faculdade, ligado aos **Objetivos de
Desenvolvimento Sustentável da ONU** (os ODS), com viés social e cultural. Na
faculdade, o projeto de um semestre não continua no seguinte: cada semestre
começa um novo. Por isso a trajetória tem vários produtos, e cada um levou ao
próximo. Fora da sala de aula, cada parada ensinou alguma coisa: a tecnologia
nunca foi o gargalo; o capital, a regulação e a dependência de terceiros foram.

Ao longo desse caminho, entendi que, para mim, faz mais sentido um produto
**100% digital** do que um que dependa de prototipar, validar e fabricar em
escala, de um campo de teste a que eu não tenho acesso ou da entrega de
terceiros. Por isso, levei tudo para o online, **100% remoto**.

A Verda, o Spoyler e o Iuras têm, cada um, uma camada de gestão do negócio que
atendem, como um ERP: o custo e o estoque do produtor, os fornecedores e os
pagamentos do serviço, o financeiro do escritório.

Hoje, o **Iuras** está em desenvolvimento e o **Cortex**, em uso. Os outros
estão congelados, sem previsão de retomada.

### 🛡️ Storral: soberania digital e Bitcoin
[Ver o repositório](https://github.com/artur-granai/storral) · 🎯 ODS 8 e 10 · trabalho decente e redução das desigualdades

**Como surgiu:** da pergunta "como alguém guarda o próprio dinheiro digital sem
depender de ninguém?". O Storral é um ecossistema modular de soberania digital e
segurança financeira baseado em Bitcoin, pensado para ser robusto, auditável e
centrado em quem usa. Tudo o que envolve **Bitcoin e autocustódia** fica aqui.

**Como é organizado:** em quatro divisões independentes que trabalham juntas:
- 🛠️ **Engineering:** hardware seguro, firmware e sistemas embarcados  
- 🧪 **Labs:** aplicações, experiência de uso, experimentos e protótipos  
- 🪐 **Orbit:** infraestrutura, redes, soberania e serviços de base  
- 🩺 **Care:** suporte, educação, documentação e experiência do usuário  

**A carteira física:** o primeiro passo foi uma carteira de hardware para
Bitcoin, com assinatura sem conexão com a internet. O firmware, para
microcontroladores **STM32 em C / C++**, desce até os buffers de memória e os
ponteiros de hardware. O código estava ao alcance; o difícil era prototipar,
validar e escalar a produção, com o capital que isso pede, e vencer as objeções
do mercado.

**💰 O modelo de negócio:**
- **O dispositivo:** a venda da carteira física, uma receita pontual.  
- **As transações:** uma microtaxa sobre cada transação, sempre às claras.  
- **O nó próprio:** por assinatura mensal, o acesso a uma rede exclusiva, para
  uso corporativo ou para quem quer mais privacidade. Mais rápida e com menos
  tráfego, é uma via prioritária para as transações de Bitcoin.  

> ❄️ Situação: **congelado**, sem previsão de retomada

### 🧠 Cortex: uma equipe de IA com personalidade, cargo e memória
🔒 *Repositório privado* · 🎯 ODS 9 · indústria, inovação e infraestrutura

**Como surgiu:** nasceu durante o desenvolvimento do Storral e, desde então,
orquestra os projetos como um todo: auxilia o desenvolvimento e é a ferramenta
de trabalho de cada um deles.

**O que é:** um profissional que virou máquina. A IA comum já consegue simular
a função de um funcionário; o Cortex faz isso **sem perder a memória,
sem perder o ritmo e sem acumular tokens** que deixariam a conversa cada vez
mais pesada. Cada agente tem **personalidade, cargo e memória**, e várias
inteligências menores trabalham juntas para que ele pense como uma pessoa. É
como um n8n com um cérebro a mais, dentro do código: o que o código sozinho não
resolve passa por alguns agentes, que analisam as probabilidades e devolvem um
resultado muito próximo do de um ser humano.

**O que pode fazer:** o trabalho de um funcionário, do atendimento ao cliente à
gestão interna. Pode ser a secretária, o agente de suporte ou qualquer outra
função da equipe.

**Como se monta:**
- **Um agente sozinho:** um profissional para uma função, que trabalha por conta
  própria.  
- **Um setor inteiro:** vários agentes, cada um no seu cargo, seguindo a
  hierarquia entre eles. Nenhum executa qualquer ordem: cada um responde ao seu
  chefe, como numa equipe de verdade.  

**Como trabalha:** cada agente tem um papel definido (análise, revisão,
auditoria, coordenação e decisão) e deixa rastro: toda ação gera registro, todo
registro pode gerar correção, e toda correção vira histórico.

**Como uso hoje:** cada agente ocupa uma função de TI diferente e trabalha como
um profissional da equipe; depois, eu audito o serviço que ele entregou.

**💰 O modelo de negócio:** um SaaS. Num painel online, a empresa escolhe a área,
a função e a atividade, e o agente assume o posto; ou monta o setor inteiro, com
os cargos e a hierarquia. A configuração leva de 5 a 10 minutos por agente; dali
em diante, ele segue o próprio ritmo.

> ⚙️ Situação: **em uso**, como ferramenta interna

### 🌿 Verda: do cultivo ao paciente
🔒 *Repositório privado* · 🎯 ODS 3 · saúde e bem-estar

**Como surgiu:** a cadeia da cannabis medicinal junta o produtor, a clínica e o
paciente, e cada um trabalha com dados soltos. A Verda é muito mais que
rastreabilidade e compliance: é a automação do produtor, o acompanhamento do
paciente e o mercado entre eles.

**O que faz:**
- **A automação do produtor (Verda Origin):** um equipamento no cultivo mede,
  coleta e cruza os dados (umidade do solo, temperatura e umidade do ar, o fluxo
  de água e os insumos), comanda os atuadores, como a irrigação, sugere o que dá
  para melhorar naquele cenário e aponta o risco de praga antes que ela se
  alastre. Do lote, acompanha cada fase, da semente ao produto final, com o custo
  dos insumos.  
- **O acompanhamento do paciente (Verda Care):** o tratamento, as prescrições e
  a continuidade.  
- **O marketplace:** liga fornecedores a compradores: genéticas, insumos,
  serviços e equipamentos para o produtor e, do lado do paciente, os produtos.  
- **O compliance:** a rastreabilidade e as evidências que a regulação pede.  

**Como foi pensada:** como infraestrutura digital, e não como operadora do setor
regulado: não cultiva, não prescreve e não vende o produto em nome próprio.

**Como foi feita:** mais de 400 commits em 2026: um painel em TypeScript e
Next.js, serviços em Go, controle de acesso por perfil, o controlador de campo
em ESP32 falando MQTT com TLS, certificados para os dispositivos (mTLS), Docker e
GitHub Actions.

**Por que parou:** a fase de teste em campo precisava de cultivos reais para os
ajustes finos. Um cultivo de cannabis para testar depende de autorização,
associações, liminares e parcerias com institutos de pesquisa, e esse cenário
ficou fora de alcance. A base técnica da Verda, porém, virou o núcleo dos
produtos seguintes.

**💰 O modelo de negócio:**
- **O equipamento:** a venda do equipamento de campo.  
- **A mensalidade do produtor:** mantém o cultivo ligado à inteligência da
  plataforma. Quem não quiser assinar usa o equipamento sozinho, offline.  
- **As microtaxas do marketplace:** nas compras dos pacientes e nas transações
  entre os fornecedores da cadeia de suprimentos dos produtores.  

> ❄️ Situação: **congelado**, sem previsão de retomada

### ⚡ Spoyler: o serviço e a gestão por trás dele
🔒 *Repositório privado* · 🎯 ODS 8 · trabalho decente e crescimento econômico

**Como surgiu:** dentro de casa, o projeto se chamou **HelloJob**; **Spoyler**
seria o nome comercial, se fosse ao mercado. Os dois são o mesmo projeto: uma
plataforma que liga quem precisa de um serviço a quem o presta, no estilo do
GetNinjas, com uma aplicação para cada lado (cliente, profissional, administração
e suporte), feita em React e Node.js.

**O que faria a mais:** além de cruzar a demanda com o prestador, controlaria os
fornecedores, a cobrança, o pagamento e o recebimento: uma camada de gestão,
como um ERP, por trás de cada serviço.

**Por que parou:** percebi que o resultado da tecnologia dependeria também da
qualificação e da entrega de terceiros: os prestadores. Por melhor que fosse a
plataforma, a experiência de quem contrata ficaria nas mãos de quem presta o
serviço, e isso me deixou inseguro para seguir.

**💰 O modelo de negócio:** o mesmo do GetNinjas. O prestador recebe o pedido e,
como quem aceita uma corrida no Uber, decide se quer aquele contato. Se quiser,
paga uma microtaxa e libera a proposta. A plataforma não garante o negócio:
garante o contato com quem precisa do serviço, para o negócio acontecer.

> ❄️ Situação: **congelado**, sem previsão de retomada

### ⚖️ Iuras: a convergência
🔒 *Repositório privado* · 🎯 ODS 16 · paz, justiça e instituições eficazes

**Como surgiu:** juntando as lições dos anteriores, a pergunta passou a ser:
qual produto é 100% digital, sem prototipar e fabricar em escala, sem campo de
teste regulado e sem depender da entrega de terceiros? A resposta veio do setor
jurídico. Os tribunais publicam tudo em fontes oficiais e públicas, e o trabalho
pesado (ler, separar e organizar) é justamente o que a automação faz bem. É
também o meu projeto de extensão do curso, desenvolvido com apoio de IA.

**O que é:** a gestão do escritório de advocacia, da publicação do tribunal ao
financeiro. O advogado acompanha a demanda e o próprio escritório no mesmo
lugar.

**⚙️ Do diário oficial ao prazo**

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/iuras-flow-dark.svg">
    <img src="assets/iuras-flow-light.svg" alt="Do diário oficial ao prazo: os 93 tribunais publicam cerca de 1,3 milhão de comunicações por dia; a captura lê o caderno do dia de cada tribunal; o filtro guarda só o que cita as OABs de cada escritório; uma pessoa faz a triagem; nascem o processo, o prazo e a agenda, em dias úteis." width="860">
  </picture>
</p>

**🗂️ O escritório no mesmo lugar**

- **A gestão:** agenda, casos e processos, pessoas e atendimentos, contratos e
  indicadores. O link de atendimento e o contrato para assinar saem pelo e-mail
  ou pelo WhatsApp, com a mensagem pronta.  
- **O financeiro:** os honorários de cada cliente, à vista ou parcelados em até
  60 vezes, com o vencimento de cada parcela; o que está atrasado, o que vence
  nos próximos 30 dias e o que entrou no mês; as despesas e as horas de cada
  caso. O escritório sabe, a qualquer hora, quem precisa cobrar.  
- **As contas e os acessos:** o plano e a assinatura do escritório, as contas de
  quem trabalha nele, o que cada pessoa pode ver e fazer, o app autenticador e as
  sessões abertas. Essa camada de gestão partiu da Verda e ganhou aqui a forma de
  um escritório.  
- **As aplicações:** o App do escritório, um painel de operação para a equipe e
  uma aplicação de suporte. O escritório contrata sozinho, pelo site.  

**🏗️ A arquitetura**

Sobre o núcleo herdado da Verda, cada peça é um serviço com uma função só:

| Peça | O papel | Feita em |
| :--- | :--- | :--- |
| **App** | a aplicação do escritório | Next.js |
| **Hub** | a conta: o login, a sessão, os convites, o plano e a assinatura | Go |
| **API** | o trabalho do escritório: publicações, triagem, processos, prazos, agenda, pessoas, contratos e financeiro | Go |
| **Ingest** | a captura: lê o diário nacional, tribunal por tribunal, e guarda só o que interessa | Go |
| **Worker** | o segundo plano: os eventos, o resumo diário por e-mail e o pacote de dados do escritório | Go |
| **Platform**, **Console** e **Support** | a operação: o painel da equipe e a aplicação do suporte | Go e Next.js |
| **Backup** | as cópias cifradas e o teste de restauração | Go |
| **Dados** | PostgreSQL, Redis para os eventos e armazenamento compatível com S3 para os arquivos | — |

**🛡️ A segurança, desde o desenho**

| Garantia | Como funciona |
| :--- | :--- |
| **Cada escritório isolado** | o próprio PostgreSQL filtra cada consulta pelo escritório de quem pergunta: segurança por linha (RLS) em 112 tabelas |
| **Auditoria que não se apaga** | o banco recusa alterar ou apagar um registro, e um hash encadeado, selado a cada minuto e conferido todo dia, denuncia qualquer adulteração |
| **Duas pessoas no que é sensível** | as ações críticas do painel de operação só valem com a aprovação de um segundo membro da equipe |
| **Acesso com segundo fator** | app autenticador e sessão de 12 horas, que cai com 2 horas sem uso |
| **Nenhum segredo no código** | varredura de senhas e chaves a cada commit e em cada envio ao GitHub |
| **Cópias que voltam** | cifradas em AES-256 e restauradas todo dia num banco à parte, para provar que funcionam |

**🛣️ As fases**

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/iuras-phases-dark.svg">
    <img src="assets/iuras-phases-light.svg" alt="As fases do Iuras: a base, a captura, o escritório, a operação, a contratação e a prontidão estão feitas; a primeira versão estável está em andamento; a produção, a cobrança automática e o marketplace vêm a seguir." width="860">
  </picture>
</p>

<details>
<summary>O que entra em cada fase</summary>

1. ✅ **A base:** o núcleo herdado da Verda: a identidade, o isolamento de cada escritório e a auditoria.  
2. ✅ **A captura:** o diário nacional lido todo dia, a triagem, a entrega por setor e os prazos em dias úteis.  
3. ✅ **O escritório:** pessoas e atendimentos, casos e processos, a agenda, o financeiro e o contrato assinado por link.  
4. ✅ **A operação:** o painel da equipe e a aplicação de suporte.  
5. ✅ **A contratação:** o escritório contrata sozinho, pelo site, com os termos de uso e a política de privacidade.  
6. ✅ **A prontidão:** a conta única, a bateria de testes, a carga, o ensaio da produção, as sessões e o app autenticador.  
7. 🔄 **A primeira versão estável:** tudo o que foi feito, fechado e conferido numa versão só, pronta para ir ao ar.  
8. ⏳ **A produção:** o primeiro escritório usando o Iuras de verdade.  
9. ⏳ **A cobrança automática:** o boleto, o Pix e o lembrete por e-mail e WhatsApp na data marcada.  
10. ⏳ **O marketplace:** as campanhas dos escritórios, pagas por clique ou por acesso.  

</details>

**📈 Em números**

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/iuras-numbers-dark.svg">
    <img src="assets/iuras-numbers-light.svg" alt="O Iuras em números: 710 commits em 18 dias, 995 testes automatizados em Go, 331 telas em três aplicações, 144 mil linhas de Go sem os testes, 168 mil linhas de TypeScript, 580 rotas de API em OpenAPI, 188 tabelas no PostgreSQL, 93 tribunais lidos todo dia e 1,3 milhão de comunicações por dia." width="860">
  </picture>
</p>

**💰 O modelo de negócio:**
- **A mensalidade do escritório:** contratada sozinha, pelo site.  
- **O marketplace, na segunda etapa:** o escritório com uma especialidade ou uma
  equipe específica contrata campanhas de divulgação, inclusive a exibição em
  páginas de parceiros, e paga por clique ou por acesso, como no marketing
  digital, dentro das regras de publicidade da OAB.  
- **Para o cliente do escritório, não há custo:** ele é consequência da
  tecnologia.  

> 🟢 Situação: **em desenvolvimento ativo** · protótipo avançado

### 📦 Estudos e trabalhos complementares
- **[Site comercial](https://github.com/artur-granai/projeto-website-comercial):**
  um site institucional usado como laboratório de desenvolvimento web e
  marketing digital, com campanhas no Google Ads (taxa de clique de 7,31%,
  contra uma média de mercado de 2 a 3%).  
- **[Estudos de Ciência da Computação](https://github.com/artur-granai/computer-science):**
  algoritmos e fundamentos de sistemas.  

---

## 📊 Atividade

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=artur-granai&show_icons=true&count_private=true&theme=radical" height="165"/>
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=artur-granai&theme=radical" height="165"/>
</p>

---

## 🌐 Contato

Quer trocar ideia sobre algum projeto? É só chamar.

- **LinkedIn:** https://www.linkedin.com/in/artur-granai-filho  
- **E-mail:** arturgranaif@gmail.com  

---

> **A segurança é consequência de como os sistemas são desenhados, operados e observados.**
