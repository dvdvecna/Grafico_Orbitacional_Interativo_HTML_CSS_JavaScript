# **Gráfico Orbitacional Interativo \- Ecossistema Sinova MT**

Este projeto consiste em uma animação interativa desenvolvida com HTML, CSS e JavaScript puro, criada para substituir um elemento iframe do Genially, oferecendo melhor performance, customização e responsividade.

O gráfico exibe um elemento central fixo com múltiplos "selos" (bullets) que orbitam ao seu redor em diferentes trajetórias e velocidades, simulando um sistema solar. A animação é contínua, mas pausa elegantemente quando o usuário passa o mouse sobre a área, permitindo cliques fáceis nos selos, que funcionam como links.

## **✨ Funcionalidades**

* Animação Fluida: Utiliza animações CSS para garantir um movimento suave e performático.  
* Múltiplas Órbitas: Suporta a configuração de múltiplas órbitas, cada uma com seu próprio raio, velocidade e conjunto de elementos.  
* Interatividade: A animação pausa ao passar o mouse (hover), facilitando a interação do usuário.  
* Responsividade: O layout se adapta a diferentes tamanhos de tela, garantindo uma boa visualização em desktops e dispositivos móveis.  
* Customização Fácil: Todas as configurações importantes (imagens, links, durações) são centralizadas no código JavaScript para fácil manutenção.  
* Sem Dependências: Construído inteiramente com tecnologias web nativas (HTML, CSS, JS), sem a necessidade de bibliotecas ou frameworks externos.

## **📂 Estrutura de Arquivos**

Para que o projeto funcione corretamente, a estrutura de pastas deve ser a seguinte:

/seu-diretorio-raiz/  
│  
├── grafico\_sinova.html  (ou o nome que você der ao arquivo principal)  
│  
└── /selos\_grafico/  
    ├── sinovamt.png  
    ├── acelera\_color.png  
    ├── BIP\_COLOR.png  
    ├── CdI\_Color.png  
    ├── ... (todas as outras 11 imagens dos selos)

* grafico\_sinova.html: O arquivo principal que contém todo o código HTML, CSS e JavaScript.  
* /selos\_grafico/: Uma pasta no mesmo nível do arquivo .html que deve conter todas as imagens utilizadas, tanto o selo central (sinovamt.png) quanto os 11 selos orbitantes.

## **🚀 Como Usar e Customizar**

Todo o controle do gráfico está centralizado dentro da tag \<script\> no final do arquivo grafico\_sinova.html.

### **1\. Configurando as Órbitas e os Selos**

Localize a constante orbits no JavaScript. Ela é um array de objetos, onde cada objeto representa uma órbita.

document.addEventListener('DOMContentLoaded', function() {  
    // \--- CONFIGURAÇÃO DO SISTEMA SOLAR COM 2 ÓRBITAS \---  
    const orbits \= \[  
        {  
            // Órbita 1: 5 bullets  
            radius: '35%',  
            duration: 30, // Duração em segundos  
            bullets: \[  
                { image: 'PEIPPMT\_Original\_Color.png', link: 'https://seu-link-aqui.com' },  
                { image: 'innovatrix\_02a.png', link: '\#' },  
                { image: 'JDI-COLOR.png', link: '\#' },  
                { image: 'acelera\_color.png', link: '\#' },  
                { image: 'FLGNTNV\_COLOR.png', link: '\#' },  
            \]  
        },  
        {  
            // Órbita 2: 6 bullets  
            radius: '50%',  
            duration: 45, // Duração em segundos  
            bullets: \[  
                { image: 'BIP\_COLOR.png', link: '\#' },  
                { image: 'sinotas\_selo.png', link: '\#' },  
                // ... e assim por diante  
            \]  
        }  
    \];  
    // ... o resto do código  
});

Para customizar:

* radius: Define o raio da órbita (a distância do centro). Use valores em porcentagem (%) para manter a responsividade.  
* duration: É o tempo, em segundos, que os selos levam para completar uma volta (360°). Valores maiores resultam em uma rotação mais lenta.  
* bullets: É um array contendo os selos daquela órbita.  
  * image: O nome do arquivo da imagem (ex: 'meu\_selo.png'). O arquivo deve estar na pasta selos\_grafico.  
  * link: A URL de destino para quando o selo for clicado. Use '\#' se não quiser um link.

### **2\. Alterando a Imagem Central**

A imagem do selo central é definida diretamente na tag \<img\> dentro do HTML. Localize esta linha para alterá-la:

\<div class="center-bullet"\>  
    \<img src="selos\_grafico/sinovamt.png" alt="SINOVA MT" onerror="this.style.display='none'; this.parentElement.innerHTML \= 'SINOVA MT';"\>  
\</div\>

### **3\. Ajustes Finos (CSS)**

Caso precise de ajustes visuais, as principais classes CSS a serem modificadas estão no início do arquivo, dentro da tag \<style\>:

* .center-bullet: Controla a aparência do elemento central.  
* .bullet: Controla o tamanho e a aparência dos selos orbitantes.  
* \#orbit-container: Controla o tamanho máximo de todo o componente.

## **💡 Lógica da Animação**

A animação é obtida através de uma combinação de duas rotações CSS opostas:

1. .spoke (O Raio Invisível): Um elemento div invisível que se estende do centro até a borda do contêiner. Ele possui uma animação (rotate-orbit) que o faz girar 360°.  
2. .bullet (O Selo): O selo é posicionado na ponta do .spoke. Ele possui uma animação de contra-rotação (counter-rotate) que gira \-360° na mesma duração.

O resultado é que o raio gira, carregando o selo em uma órbita, enquanto a contra-rotação do selo o mantém sempre na vertical, sem girar junto com o raio.

A distribuição inicial sem sobreposição é garantida pela propriedade animation-delay no JavaScript, que é calculada para cada selo de forma a posicioná-lo em um ponto de partida único em sua trajetória.

