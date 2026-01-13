
# Descrição do Projeto

O Pet&Style foi uma pagina criada no inicio do curso com o objetivo de utilizar diferentes métodos de estilização, através do uso de frameworks. Nesse projeto foi utilizado o Tailwind, é um framework CSS visando a utilidade, que fornece várias dessas classes utilitárias, opinativas e de propósito único, que você pode usar diretamente dentro de sua marcação de texto para projetar um elemento.

O objetivo desta página, é criar um site para um petshop no qual o cliente poderia encontrar diversos tipos de produtos e serviços para o seu pet. Podendo encontrar comentários de outros clientes e um sac para tirar dúvidas. 


# Análise Inicial (Antes das Melhorias)

A análise inicial foi realizada utilizando a ferramenta Lighthouse, foi possível observar alguns gargalos quanto a renderização de imagens, pois possuiam um tamanho muito grande >7mb, além do CLS elevado causado principalmente por imagens sem dimensões definidas, o que gerava mudanças de layout durante o carregamento.

# Melhorias Aplicadas

- Substituição do Tailwind CSS via CDN por build local compilado e minificado
- Conversão de imagens para formatos .webp;
- Definição de atributos width e height nas imagens;
- Aplicação de loading="lazy"` em imagens não críticas;

# Análise Final (Depois das Melhorias)

A partir das melhorias aplicadas, é possivel observar que o CLS melhorou consideravelmente, indo de 0.32, na primeira verificação, para 0 após as melhorias aplicadas (Fig.1). Em A, é possivel observar os parametros do Lighthouse antes da aplicação das melhorias. Em B, é possível observar os parametros do Lighthouse após as melhorias aplicadas. A redução no CLS aponta para uma establização do layout, evitando a quebra da página e melhorando a experiencia do usuário.

Fig.1 - Comparativo do antes e depois das melhorias

![Antes e Depois](imagens/antes-depois.png)

