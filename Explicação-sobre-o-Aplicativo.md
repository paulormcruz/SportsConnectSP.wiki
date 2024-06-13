# Funcionalidades e composição das telas do aplicativo

<p align="justify">
A aplicação consistirá em diversas funcionalidades destinadas a oferecer uma experiência completa aos usuários. Inicialmente, será apresentada uma tela de boas-vindas, que servirá como uma introdução ao aplicativo, destacando sua proposta, objetivos e relevância para a cidade de São Paulo.
Posteriormente, o usuário será direcionado para uma *tela de menu*, onde poderá acessar diferentes tópicos/seções, tais como *"Informações"* e *"Unidades de CEs por Região"*, além de *"Como solicitar a carteirinha?"* e *"Feedback"*. Ao selecionar a opção "Informações", será fornecido um panorama detalhado sobre os Centros Esportivos (CEs), incluindo seu funcionamento, as atividades e aulas disponíveis, bem como sua importância para a comunidade. Utilizaremos *textos explicativos* e *imagens* para facilitar* a compreensão do conteúdo.

Após explorar as informações gerais, o usuário retornará à tela de menu e poderá acessar a seção "Unidades por Região". Nesta parte do aplicativo, serão disponibilizadas descrições de pelo menos *uma unidade em cada região: Zona Oeste, Zona Sul, Zona Norte e Zona Leste*. Para tornar a experiência mais interativa, implementaremos um *carrossel de imagens*, permitindo ao usuário visualizar diversas fotos de cada unidade. Além disso, incluiremos um *botão de localização*, que, ao ser acionado, direcionará automaticamente o usuário para o Google Maps com o endereço da unidade em questão. É importante ressaltar que essa funcionalidade estará disponível para todas as unidades apresentadas em cada região (tela).

Quando retornar ao menu, o usuário notará a presença de outro botão: "Como solicitar a carteirinha?". Este botão direciona o usuário a uma explanação detalhada sobre o processo de solicitação da carteirinha, essencial para participar das atividades e aulas em qualquer Centro Esportivo (CE). Nesta tela, são fornecidos os *comandos* e *documentos necessários* para efetuar a solicitação da carteirinha. É importante destacar que essa interface é explicativa, combinando textos elucidativos com imagens ilustrativas para facilitar o entendimento do procedimento.

E, por fim, retornando novamente a tela de menu, o usuário quando acessar todas as páginas, terá a opção da tela *"Feedback"*, uma vez que, o usuário poderá preencher os dados com nome, e-mail e o texto com o feedback, logo enviará (botão: Enviar). Depois, na próxima tela, aparecerá todas as informações colocadas por esse usuário. Como segurança, o usuário deverá apertar agora no botão Confirmar, para confirmação, e se está ciente com o feedback dado.
* Obs.: Vale ressaltar que o usuário pode escolher o tópico/sessão que quer ver primeiro, mas se seguir a ordem acima será mais útil para entendimento e compreensão do conteúdo do aplicativo. </p>

# Mapa de Navegação

O mapa de navegação de um aplicativo é uma representação visual da estrutura e fluxo do aplicativo, mostrando como os diferentes telas ou seções se conectam umas às outras.

<strong>Tela de boas-vindas</strong> <br>
├── *Tela: Menu* <br>
│   ├── Tela: Informações <br>
│        * ├── Botão: Voltar à Tela de boas-vindas <br>
│        ... <br>
│   ├── Tela: Unidades de CEs por região <br>
│        * ├── Botão: Voltar à Tela de boas-vindas <br>
│         ... <br>
│   ├── Tela: Como solicitar a carteirinha? <br>
│        * ├── Botão: Voltar à Tela de boas-vindas <br>
│         ... <br>
│   └── Tela: Feedback <br>
│        * ├── Botão: Voltar à Tela de boas-vindas <br>
│         ... <br>

<p align="justify">
– Sobre o mapa de navegação, basicamente o usuário acessa a tela inicial e clica na barra de menu, onde vai ser direcionado para a tela de menu. Dessa forma, tem os tópicos que pode escolher, cada uma apresenta o tópico abordado e, quando o usuário acessar todas as telas do tópico escolhido volta automaticamente para a tela inicial e clica na barra de menu, onde vai ser direcionado para a tela de menu e acessa um outro tópico que quer ver. Assim por diante... </p>

# Proposta do aplicativo

<p align="justify">
A proposta de um aplicativo sobre os Centros Esportivos (CEs) em São Paulo é fornecer uma plataforma informativa e interativa para os cidadãos da cidade, facilitando o acesso e o uso desses espaços públicos dedicados ao esporte e lazer. Dessa forma, ajuda a comunidade a se manter informada sobre as atividades e eventos nos CEs, além de contribuir para o fortalecimento da comunidade ao promover a integração social por meio do esporte e atividades físicas na sociedade atual. </p>
