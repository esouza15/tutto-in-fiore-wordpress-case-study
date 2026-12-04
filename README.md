# Case Study: Tutto in Fiore — Custom WordPress Architecture, Performance & High-Conversion E-Commerce

**High-Performance Funeral & Artisanal Floral E-Commerce (Mobile-First)**
Um ecossistema WordPress de alta performance desenvolvido sob medida (zero page builders), com código PHP/CSS puro, sistema customizado de logging e antifraude em Python, engenharia de conversão para Google Ads e Design System focado em UX emocional.

🔗 **Link do Site:** [https://tuttoinfiore.com.br/](https://tuttoinfiore.com.br/)

---

## 📱 Preview da Interface (Desktop)

<p align="center">
  <img src="https://tuttoinfiore.com.br/wp-content/uploads/2026/12/tela-01-2026.png" alt="Demonstração da Interface Mobile-First Tutto in Fiore" width="100%" style="max-width:800px; border-radius: 8px;" />
</p>

*Interface do site Tutto in Fiore projetada para carregamento ultra-rápido, clareza visual e navegação sem atrito em momentos de urgência.*

---

## 🎯 Resumo Executivo & Impacto de Negócio

- **Engenharia Mobile-First (88% do Tráfego):** Interface responsiva ultra-fluida com carregamento em milissegundos, desenvolvida para usuários em momentos de urgência e delicadeza emocional.
- **Mitigação de Fraude de Cliques (AdTech & Antifraude):** Middleware PHP próprio para captura de telemetria de acessos combinado com auditoria automatizada em Python (log_tutto_*.csv) para identificar bots e proteger o orçamento do Google Ads.
- **Estratégia SEO Hiperlocal vs. Infomediários:** Supremacia de relevância orgânica e paga sobre concorrentes nacionais ao ancorar a copy e metadados nos cemitérios locais de Campo Grande-MS.
- **Otimização da Taxa de Conversão (CRO):** Reestruturação completa do funil de conversão no Google Ads (eliminando métricas de cliques acidentais *fat finger* ) e integração de rotas diretas para WhatsApp com payloads dinâmicos.

---

## 🛠️ Stack Tecnológica Implementada

| Domínio | Tecnologias & Desenvolvimento Chave |
| --- | --- |
| **Engine CMS & Backend** | WordPress (Desenvolvimento de Tema Customizado em PHP, Zero Page Builders), WooCommerce, Ambiente LAMP (Apache/MySQL/PHP) |
| **Front-End & UI/UX** | CSS3 Puro (Flexbox/Grid, Tokens CSS, Responsivo), JavaScript Vanilla (ES6+), Splide.js, GLightbox, Phosphor Icons |
| **DevSecOps & Telemetria** | Middleware PHP de Logging, Detecção de Bots/User-Agents Falsos, Script Python para Análise de Logs (em csv), Estratégia de Repositório Dividido ("Vitrine e Cofre") |
| **Growth & AdTech** | Google Ads Hiperlocal (PPC), Yoast SEO Head Bridge, Correções Contact Form 7 (Sintaxe Pipe), WhatsApp Business API Integrada |
| **Design System & Branding** | Design System V.3 (Tipografia Editorial Cormorant Garamond + Lato, Paleta Sóbria, Alvos de Toque Mobile) |

---

## 🏗️ Arquitetura Técnica do Tema (tuttoinfiore-tema)

```
tuttoinfiore-tema/
├── assets/
│   ├── css/
│   │   ├── style.css         # CSS Principal & Tokens do Design System V.3
│   └── js/
│       ├── script.js         # Lógica do Menu Mobile, Modais e Componentes
│       └── splide.min.js     # Carrossel Leve Sem Dependência de jQuery
├── inc/
│   ├── logger.php            # C Customizado de Telemetria e Logs CSV
│   └── woocommerce.php       # Suporte Nativo e Loops WP_Query Customizados
├── templates/
│   └── tutto-in-fiore.php # Template Dedicado da Landing Page (Alta Conversão)
├── functions.php             # Enfileiramento, Hooks CF7, Yoast SEO Bridge & Logs
└── header.php / footer.php   # Estrutura HTML5 Semântica e Leve
```

---

## 💡 Destaques de Engenharia & Soluções de Negócio

### 1. Arquitetura "Zero Page Builder" (Alta Performance)

- Desenvolvimento PHP/CSS nativo, eliminando *plugins* pesados (como Elementor ou Divi) para garantir notas máximas no Google PageSpeed para SEO e Préticas Recomendadas em equilíbrio com o peso das imagens de qualidade (exigido pela experiência com o visitante enlutado).
  
- Consultas diretas via WP_Query para renderização dinâmica das vitrines de produtos do WooCommerce.
  
- Adição da biblioteca **Splide.js** para carrosséis touch-friendly sem peso do jQuery.
  
  ### 2. Middleware de Telemetria & Proteção de Orçamento (Python + PHP)
  
- ```
  [Tráfego de Entrada] ➔ [Middleware PHP (Captura de Telemetria)] ➔ [Logs CSV Diários]
                                                                          │
                                                                          ▼
  [Google Ads Exclusões] ◄── [Lista de IPs] ◄── [Script Python (Auditoria & Detecção de Bots)]
  ```
  
- **Captura de Telemetria:** Interceptação de requisições com geração diária de logs CSV (log_***.csv).
  
- **Dados Capturados:** Timestamp (Fuso Campo Grande GMT-4), Endereço IP, Origem do Tráfego (gclid, UTMs, Orgânico), URL Solicitada e User-Agent.
  
- **Auditoria de Fraude em Python:** Script automatizado que analisa os logs diários, detecta navegadores headless e padrões de *click farm* , alimentando o arquivo ips_bloqueados.txt para exclusão de IPs no Google Ads.
  
  ### 3. Engenharia de Conversão & Integração WhatsApp API
  
- **Payloads Dinâmicos via WhatsApp API:** Botões de produtos programados com URLs dinâmicas que formatam automaticamente a mensagem no WhatsApp do vendedor (nome do produto, SKU e destino da entrega).
  
  ### 4. SEO Técnico Hiperlocal & Yoast SEO Bridge
  
- Sincronização entre o template PHP e o Yoast SEO através da injeção limpa de metadados via wp_head().
  
- Alinhamento de palavras-chave de alta intenção e ancoragens de Sitelinks para elevação do **Índice de Qualidade (Quality Score)** nos leilões do Google Ads, reduzindo o CPC médio.
  

---

## 🔒 Segurança e Modelo de Repositório Dividido ("Vitrine e Cofre")

Para manter o portfólio público sem expor dados operacionais sensíveis:

- **Repositório Público (tuttoinfiore-tema):** Contém todo o código do tema WordPress, folhas de estilo do Design System, scripts e templates PHP para avaliação de recrutadores e clientes.
- **Repositório Privado (Infra & Logs):** Mantém sob sigilo via .gitignore os arquivos wp-config.php, logs diários de acesso (log_tutto_*.csv), listas de IPs bloqueados e scripts de infraestrutura do servidor.

---

## 👨‍💻 Habilidades Empregadas

- **Full-Stack WordPress Engineering:** PHP nativo, WooCommerce, Hooks/Filters, Yoast Integration.
- **Front-End & UI/UX Design:** CSS3 responsivo, Design System V.3, Arquitetura Mobile-First, Performance/Core Web Vitals.
- **Data Engineering & AdTech:** Python para automação e análise de dados, Telemetria em PHP, Proteção Antifraude no Google Ads, CRO.
- **Visão de Negócio & Strategic Marketing:** Hiperlocalização de marca, Posicionamento B2B/B2C, Gestão de Campanhas PPC.

---

## 📚 Créditos, Licenças & Recursos Utilizados

A construção deste projeto seguiu rigorosos padrões de software livre, código aberto e respeito a licenças de recursos de terceiros:

| Recurso / Biblioteca | Tipo / Categoria | Licença | Descrição / Uso no Projeto |
| --- | --- | --- | --- |
| **[WordPress](https://wordpress.org/)** | CMS Engine | GPLv2 or later | Core CMS responsável pela gestão de conteúdos e rotas. |
| **[WooCommerce](https://woocommerce.com/)** | E-Commerce Platform | GPLv3 | Estrutura de catálogo, checkout e dados de produtos. |
| **[Phosphor Icons](https://phosphoricons.com/)** | Icon Set | MIT License | Família de ícones vetoriais leves e consistentes com o Design System. |
| **[Cormorant Garamond](https://fonts.google.com/specimen/Cormorant+Garamond)** | Typography | SIL Open Font License (OFL) | Fonte serifada clássica utilizada nos títulos (H1/H2) para transmitir solenidade. |
| **[Lato](https://fonts.google.com/specimen/Lato)** | Typography | SIL Open Font License (OFL) | Fonte sem serifa moderna utilizada no corpo do texto para máxima legibilidade mobile. |
| **[Contact Form 7](https://wordpress.org/plugins/contact-form-7/)** | Plugin | GPLv2 or later | Engine de formulários ajustada via hooks PHP customizados. |

---

<p align="center">
  <b>Tutto in Fiore</b> — Homenagens Florais & Design Autoral<br>
  <i>Desenvolvido com foco em alta disponibilidade, empatia visual e eficiência técnica.</i>
</p>
