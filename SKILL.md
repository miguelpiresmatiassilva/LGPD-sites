# LGPD na criação de sites

## Quando usar (sem gatilho, é padrão)

Esta skill **não tem comando com `/`**. Ela é consultada automaticamente **durante a criação ou reforma de qualquer site**: landing page, site institucional, formulário, loja, área de cliente, página de orçamento/agendamento. Antes de entregar o site, passe pelo checklist de 100 itens abaixo e corrija o que estiver fora — igual llms.txt, robots.txt e sitemap.xml fazem parte da entrega, a LGPD também faz.

A ideia: o site nasce certo, em vez de o dono descobrir o problema depois de uma reclamação.

## O essencial da LGPD, em linguagem prática

Lei Geral de Proteção de Dados Pessoais, **Lei nº 13.709/2018**. Vale para qualquer negócio que coleta, guarda ou usa dado de pessoa no Brasil — tamanho não isenta, só muda o tamanho do risco.

- **Dado pessoal** é qualquer informação que identifica ou pode identificar uma pessoa: nome, telefone, WhatsApp, e-mail, CPF, endereço, placa de veículo, foto, localização, IP, cookie que rastreia. Se juntando dois dados dá pra saber quem é a pessoa, é dado pessoal.
- **Dado sensível** é o que pode gerar discriminação e tem proteção reforçada: saúde, religião, opinião política, origem racial/étnica, dado genético/biométrico (rosto, digital), vida sexual, filiação a sindicato/partido. Site de negócio pequeno quase nunca precisa disso — se aparecer, pare e trate como caso complexo.
- **Base legal** é o motivo jurídico pra tratar o dado. As três que um site comum usa:
  - **Consentimento**: a pessoa autoriza de forma livre e clara (ex.: checkbox desmarcado que ela marca pra receber novidades). Pode ser retirado a qualquer momento.
  - **Execução de contrato**: o dado é necessário pra entregar o que a pessoa pediu (ex.: nome e endereço pra fazer a entrega, telefone pra responder o orçamento que ela solicitou). Não precisa de checkbox, mas precisa ser só o necessário.
  - **Legítimo interesse**: uso razoável que a pessoa esperaria (ex.: segurança do site, prevenção a fraude). Não é carta branca pra marketing — pra propaganda, o caminho seguro é consentimento.
- **Princípios que decidem o desenho do site**: **finalidade** (coletar pra um motivo declarado), **necessidade/minimização** (só o mínimo pra esse motivo), **transparência** (a pessoa sabe o que é coletado e por quê), **segurança** (proteger o que guardou), **não discriminação** e **responsabilização** (conseguir provar que fez certo).
- **Direitos do titular**: a pessoa pode pedir acesso aos dados dela, correção, exclusão, informação sobre com quem foi compartilhado e revogação do consentimento. O site precisa de um canal pra isso (e-mail ou WhatsApp comercial serve).
- **Criança e adolescente**: dado de criança (até 12 anos incompletos) só com consentimento específico de pai/mãe/responsável; adolescente tem proteção reforçada e o tratamento deve ser no melhor interesse dele. Site voltado a menor, ou que coleta dado de menor, é caso complexo.
- **ANPD e multas**: quem fiscaliza é a Autoridade Nacional de Proteção de Dados (ANPD). As sanções vão de advertência a multa de **até 2% do faturamento no Brasil, limitada a R$ 50 milhões por infração** (art. 52, II, da LGPD), além de bloqueio/exclusão dos dados e publicização da infração. Pra negócio pequeno, o estrago real costuma ser reputação, reclamação e processo do consumidor — a multa é o teto, não o piso, e ninguém deve vender medo com o número máximo.

## Checklist de 100 itens do site seguro

Passe item por item antes de entregar. Se um item não se aplica (site sem formulário, por exemplo), risque conscientemente — não por esquecimento.

### Coleta e minimização

1. Cada dado coletado tem finalidade declarada e escrita (numa linha, sem juridiquês).
2. Cada campo de formulário tem um motivo; campo sem finalidade é removido.
3. Não pedir CPF, RG ou data de nascimento quando nome + contato resolvem.
4. Não pedir endereço completo quando só cidade/bairro bastam.
5. Não coletar localização precisa (GPS) se área aproximada resolve; se coletar, pedir permissão do navegador e explicar por quê.
6. Não gravar áudio/vídeo/foto do visitante sem necessidade e sem aviso claro.
7. Dado que o site não usa não é coletado "pra depois" — coleta futura pede consentimento futuro.
8. Antes de adicionar qualquer coleta nova, perguntar: "o que quebra se eu não coletar isso?" Se nada quebra, não coleta.

### Formulários

9. Formulário diz, acima do botão, pra que os dados serão usados.
10. Campos obrigatórios são só os indispensáveis; o resto é opcional e marcado como opcional.
11. Formulário não pede dado sensível (saúde, religião etc.) sem caso complexo tratado.
12. Mensagem de sucesso não expõe dado de outra pessoa nem confirma cadastro alheio.
13. Erro de validação não vaza informação (ex.: "este e-mail já tem conta" só quando necessário e pensado).
14. Formulário tem proteção anti-spam que não coleta dado extra além do necessário.
15. Upload de arquivo (foto, documento) só quando necessário, com aviso do que será feito com ele.
16. Resposta do formulário vai pra destino conhecido e controlado pelo dono (e-mail, CRM, WhatsApp comercial) — nunca pra caixa pessoal esquecida.

### Consentimento

17. Checkbox de consentimento começa **desmarcado**, sempre.
18. Consentimento de marketing é separado do consentimento pra responder o pedido.
19. Texto do consentimento diz quem coleta, o quê, pra quê e como cancelar.
20. Consentimento não vem escondido dentro dos termos de uso.
21. Recusar o consentimento não bloqueia o serviço principal quando ele não depende disso.
22. Registrar quando e como cada consentimento foi dado (data, texto aceito) pra conseguir provar.
23. Cancelar (descadastrar) é tão fácil quanto aceitar — link ou resposta simples, sem labirinto.
24. Consentimento antigo de lista comprada/emprestada não vale: lista sem origem comprovável não se usa.

### Cookies, analytics e pixel

25. Inventariar todos os cookies que o site grava antes de escrever o banner.
26. Cookie essencial (login, carrinho, segurança) pode funcionar sem consentimento, mas é citado na política.
27. Cookie de analytics/marketing só grava depois do aceite.
28. Banner oferece **aceitar e recusar** com o mesmo destaque visual.
29. "Continuar navegando" não conta como aceite.
30. Recusar não gera punição: o site funciona sem rastreamento.
31. Google Analytics/Meta Pixel configurados pra não disparar antes do consentimento.
32. Existe jeito de mudar a escolha depois (link "cookies" no rodapé reabrindo o banner).

### Política de privacidade e termos

33. Política de privacidade linkada no rodapé de todas as páginas.
34. Política em português claro, sem copiar texto de empresa grande falando de dado que o site nem coleta.
35. Política lista os dados coletados um por um, com a finalidade de cada um.
36. Política nomeia as ferramentas/terceiros que recebem dados (analytics, formulário, pagamento).
37. Política diz o prazo de guarda e o canal pra exercer direitos.
38. Política tem data de última atualização e é revisada quando o site muda.
39. Termos de uso separados da política de privacidade; nenhum dos dois esconde coleta.

### Segurança

40. HTTPS em todo o site, com redirecionamento de HTTP pra HTTPS.
41. Certificado válido e renovação automática conferida.
42. Painel/admin com senha forte e única, nunca senha padrão de fábrica.
43. Autenticação em dois fatores no painel, hospedagem e e-mail do negócio quando disponível.
44. Acesso ao painel só pra quem precisa; ex-funcionário tem acesso removido.
45. CMS, plugins e temas atualizados; plugin abandonado é removido.
46. Backup automático ligado e teste de restauração feito pelo menos uma vez.
47. Formulário e área de cliente protegidos contra tentativa repetida de login (limite de tentativas/captcha).

### Armazenamento e prazo de guarda

48. Saber e anotar onde cada dado fica: hospedagem, e-mail, planilha, CRM, celular.
49. Dado de cliente não mora em planilha solta sem senha nem em pen drive sem controle.
50. Prazo de guarda definido por tipo de dado (ex.: orçamento não fechado apaga em 12 meses).
51. Exclusão no prazo é executada de verdade, não só prometida na política.
52. Backup antigo também expira; apagar do site e manter pra sempre no backup é não apagar.
53. Ao trocar de ferramenta/fornecedor, migrar e apagar a cópia antiga.

### Compartilhamento com terceiros e ferramentas

54. Listar toda ferramenta que recebe dado do visitante (analytics, pixel, chat, mapa, vídeo embutido, fonte externa).
55. Embed de vídeo/mapa/rede social só carrega depois de clique ou consentimento quando ele rastreia.
56. Não vender nem alugar lista de contatos de clientes.
57. Não compartilhar dado com parceiro sem finalidade declarada e base legal.
58. Ferramenta gratuita que "paga com dados" é avaliada antes de entrar no site.
59. Ao remover uma ferramenta, remover também o código dela do site (pixel esquecido continua coletando).

### Direitos do titular e canal de atendimento

60. Canal visível (e-mail ou WhatsApp comercial) pra pedidos sobre dados pessoais.
61. Dono sabe que precisa responder pedido de titular e em prazo razoável.
62. Processo simples pra localizar todos os dados de uma pessoa quando ela pede acesso.
63. Processo simples pra corrigir dado errado a pedido da pessoa.
64. Processo simples pra excluir dado a pedido, respeitando o que a lei manda guardar (ex.: nota fiscal).
65. Pedido de exclusão não exige que a pessoa crie conta ou preencha formulário gigante.
66. Respostas a titulares não expõem dado de terceiros no caminho.

### Crianças e adolescentes

67. Site não voltado a criança não coleta dado de criança de propósito.
68. Se o público inclui criança (até 12 anos incompletos), coleta só com consentimento específico do responsável.
69. Linguagem e desenho não induzem criança a entregar dado sem entender.
70. Foto/vídeo de criança no site só com permissão clara do responsável.

### Dados sensíveis e saúde

71. Site comum não coleta dado sensível; se o negócio é saúde/religião/etc., tratar como caso complexo.
72. Formulário de clínica/terapia não pede detalhe de saúde além do necessário pra agendar.
73. Dado de saúde não vai pra analytics, pixel nem ferramenta de marketing.
74. Biometria (rosto, digital, voz) só com necessidade real, consentimento específico e ajuda profissional.

### E-commerce e pagamento

75. Pagamento processado por gateway conhecido; site não guarda número completo de cartão.
76. Checkout pede só dado necessário pra entrega e nota; cadastro não é obrigatório pra comprar quando dá pra vender como visitante.
77. Endereço e telefone do pedido usados pra entrega, não pra marketing sem consentimento.
78. E-mails transacionais (confirmação, rastreio) separados de e-mails de promoção.
79. Conta do cliente permite ver, corrigir e pedir exclusão dos dados.
80. Preço, prazo e condição claros — transparência também é LGPD e direito do consumidor.

### WhatsApp e contato

81. Botão de WhatsApp usa número comercial do negócio, não número pessoal de funcionário/cliente.
82. Mensagem pré-preenchida do botão não carrega dado sensível.
83. Lista de transmissão/grupo só com quem autorizou receber; sair é fácil.
84. Conversa com cliente não vira print público sem permissão.
85. Contato que chamou pra orçamento não entra em campanha sem consentimento de marketing.

### Imagens, depoimentos e placas

86. Foto de cliente só com permissão clara, de preferência registrada.
87. Placa de veículo, documento e tela de sistema borrados ou fora da foto publicada.
88. Depoimento real, com nome só do jeito que a pessoa autorizou; depoimento inventado, nunca.
89. Foto de equipe/funcionário com ciência da pessoa; ex-funcionário pode pedir remoção.
90. Imagem de banco/terceiro com licença válida; foto alheia sem licença é problema de direito autoral e de imagem.

### llms.txt, robots.txt e SEO

91. llms.txt só com fato público do negócio: serviço, horário, área, contato comercial.
92. Nenhum dado pessoal de cliente/funcionário em llms.txt, robots.txt, sitemap ou metadados.
93. Página de cliente/área logada fora do sitemap e bloqueada pra robô quando aplicável.

### Acessibilidade e transparência

94. Avisos de privacidade legíveis no mobile, sem letra minúscula escondida.
95. Banner e formulários utilizáveis por teclado/leitor de tela no básico (foco visível, rótulo nos campos).

### Incidentes e vazamento

96. Plano simples de resposta: quem avisa quem, como conter, como comunicar afetados e ANPD quando a lei exigir.
97. Suspeita de vazamento não é escondida do dono nem dos clientes afetados.

### Contratos, transferência internacional e registro

98. Fornecedor que trata dado (hospedagem, CRM, gateway) tem contrato/termos que preveem proteção de dados.
99. Ferramenta que manda dado pra fora do Brasil (analytics, nuvem) é citada na política; transferência internacional segue as hipóteses da LGPD.
100. Registro de operações mantido: lista simples do que o site coleta, por quê, onde guarda, com quem compartilha e por quanto tempo — atualizada a cada mudança no site.

## Modelos curtos (adaptar, nunca copiar cego)

### Consentimento no formulário

> Ao enviar, você autoriza a [Nome do Negócio] a usar seu nome e telefone apenas para responder a este pedido de orçamento. Não enviamos propaganda sem sua autorização. Veja nossa [Política de Privacidade].

Se houver marketing, checkbox separado e desmarcado:

> ☐ Quero receber novidades e promoções da [Nome do Negócio] por WhatsApp/e-mail. Posso cancelar quando quiser.

### Estrutura da política de privacidade (negócio pequeno)

- Quem somos (nome do negócio, cidade, contato)
- Que dados coletamos (só os que o site realmente coleta)
- Para que usamos cada um (finalidade, uma linha por dado)
- Com quem compartilhamos (ex.: "ninguém", ou a ferramenta de formulário/analytics, nomeada)
- Por quanto tempo guardamos
- Cookies usados e como recusar
- Seus direitos e como exercê-los (canal de contato)
- Data da última atualização

Uma página simples, em português claro, vale mais que texto jurídico copiado de empresa grande falando de dado que o site nem coleta.

### Banner de cookies

> Usamos cookies para entender como o site é usado e melhorar sua experiência. Você pode aceitar ou recusar — o site funciona dos dois jeitos. [Aceitar] [Recusar] [Política de Privacidade]

## Exemplo: site de serviço local sem formulário

Um site de serviço local — por exemplo, SOS elétrico para caminhões: hero, serviços, botão de WhatsApp, sem formulário, sem cadastro, sem analytics. **Risco LGPD baixo**, porque quase não há coleta: o contato acontece no WhatsApp que o próprio cliente inicia, e o site só expõe dado comercial público (telefone da empresa, horário, área). O llms.txt segue a mesma regra.

O que mudaria se tivesse **formulário de orçamento online**: aí o site passa a coletar nome, telefone e talvez placa/localização do caminhão. Entram em cena finalidade declarada no formulário, política de privacidade linkada, saber onde as respostas ficam guardadas, prazo pra apagar orçamento antigo e canal pra exclusão. Não é proibido — é só fazer do jeito certo desde o desenho.

## Limite honesto

Esta skill **reduz risco e organiza** o site; ela não é advogado, não garante imunidade e não substitui análise do caso concreto. Caso complexo pede profissional: dado de saúde, site voltado a criança/adolescente, grande volume de dados, loja com pagamento e cadastro em escala, ou qualquer uso de dado sensível. Nesses casos, a skill aponta o risco e recomenda ajuda especializada — não inventa solução jurídica.

E o argumento pro cliente é o mesmo do llms.txt: custa quase nada fazer certo na criação, e sai caro consertar depois de reclamação. Site que nasce respeitando o dado do cliente também passa confiança — quem lê a política simples e honesta percebe que o negócio é sério.
