| 🇺🇸 [en](README.md) | 🇧🇷 [pt-BR](README.pt-BR.md) |
|---|---|

# Bookmarks

Uma coleção curada de links úteis, ferramentas, referências e conteúdos interessantes disponíveis na internet.

O objetivo é reunir recursos que mereçam ser descobertos, utilizados e preservados, priorizando qualidade, utilidade e conteúdos menos óbvios.

## Organização

A coleção é organizada em dois tipos de pasta:

- **Assuntos:** pastas na raiz do repositório, uma por assunto, com ferramentas, repositórios, sites, cursos e listas, independentemente da plataforma onde estão hospedados.
- **Mídias:** pastas para conteúdos que você lê, assiste ou ouve, como artigos e vídeos. Dentro delas, os conteúdos são organizados em subpastas com os mesmos nomes das pastas de assunto.

Dentro de cada pasta, os links são agrupados por tópicos e ordenados alfabeticamente.

### Assuntos

| Pasta | Descrição |
|---|---|
| [`ai-agents`](ai-agents/README.pt-BR.md) | Frameworks, plataformas e infraestrutura para agentes de IA e sistemas autônomos. |
| [`ai-assisted-development`](ai-assisted-development/README.pt-BR.md) | Agentes de programação, skills, plugins, engenharia de contexto e workflows para desenvolvimento assistido por IA. |
| [`apis-integrations`](apis-integrations/README.pt-BR.md) | APIs, protocolos, servidores MCP e integrações entre sistemas. |
| [`artificial-intelligence`](artificial-intelligence/README.pt-BR.md) | Engenharia de IA, modelos, inferência local, machine learning, ciência de dados e diretórios de ferramentas de IA. |
| [`blockchain`](blockchain/README.pt-BR.md) | Redes e implementações de blockchain. |
| [`cloud-devops`](cloud-devops/README.pt-BR.md) | Cloud, DevOps, CI/CD, containers, self-hosting, administração de sistemas e automação de workflows. |
| [`data`](data/README.pt-BR.md) | Bancos de dados, modelagem, ORMs e conjuntos de dados públicos. |
| [`design-ux`](design-ux/README.pt-BR.md) | Design de interfaces, design systems, identidade visual, diagramas e referências visuais. |
| [`documents-files`](documents-files/README.pt-BR.md) | Conversão, processamento, OCR, criação e edição de documentos e arquivos. |
| [`education-career`](education-career/README.pt-BR.md) | Cursos, materiais de referência, preparação para entrevistas, carreira e comunidades. |
| [`games`](games/README.pt-BR.md) | Jogos para jogar e recursos para desenvolver e modificar jogos. |
| [`geospatial-3d`](geospatial-3d/README.pt-BR.md) | Modelagem 3D, captura de movimento, inteligência geoespacial e geolocalização. |
| [`hardware-iot`](hardware-iot/README.pt-BR.md) | Arquitetura e aceleração de hardware, robótica, automação residencial e redes. |
| [`law`](law/README.pt-BR.md) | Legislação, jurisprudência e formalização do direito. |
| [`marketing-seo`](marketing-seo/README.pt-BR.md) | SEO, automação de marketing, prospecção de vendas e pesquisa de mercado. |
| [`multimedia`](multimedia/README.pt-BR.md) | Processamento de áudio e vídeo, transcrição, geração audiovisual e comunicação por voz e vídeo. |
| [`productivity-business`](productivity-business/README.pt-BR.md) | CRM, finanças, gestão de projetos, produtividade pessoal, publicação e business intelligence. |
| [`security`](security/README.pt-BR.md) | Segurança de aplicações, pentest, análise de malware, privacidade, segurança de agentes e forense digital. |
| [`software-architecture`](software-architecture/README.pt-BR.md) | Arquitetura de software, design patterns, system design e liderança técnica. |
| [`software-development`](software-development/README.pt-BR.md) | .NET, web e front-end, ferramentas de desenvolvimento, linguagens e ferramentas para bases de código. |
| [`sre-observability`](sre-observability/README.pt-BR.md) | SRE, observabilidade, monitoramento e gestão de incidentes. |
| [`startups`](startups/README.pt-BR.md) | Diretórios de SaaS e produtos digitais e métricas de startups. |
| [`testing-quality`](testing-quality/README.pt-BR.md) | Testes automatizados, revisão de código, engenharia reversa e migração de código. |

### Mídias

| Pasta | Descrição |
|---|---|
| [`articles`](articles/README.pt-BR.md) | Artigos e análises técnicas, organizados por assunto. |
| [`videos`](videos/README.pt-BR.md) | Vídeos individuais, organizados por assunto. Canais e playlists não são incluídos. |

Novas pastas podem ser criadas conforme a coleção crescer, como `books` e `podcasts` para novas mídias ou novas pastas de assunto quando nenhuma existente for adequada.

## Critérios de curadoria

- **Utilidade:** recursos que ofereçam conhecimento, funcionalidades ou referências relevantes.
- **Descoberta:** priorizar conteúdos menos óbvios e que mereçam ser conhecidos.
- **Qualidade:** privilegiar fontes confiáveis, projetos consistentes e conteúdos bem elaborados.
- **Organização:** cada recurso deve estar na pasta mais adequada, evitando duplicações.
- **Contextualização:** cada link deve possuir uma descrição curta que explique sua utilidade.

A proposta não é criar um diretório genérico de sites ou reunir serviços populares, mas construir uma coleção de referências que realmente valham a pena guardar e compartilhar.

## Idiomas

Os conteúdos são originalmente escritos em português brasileiro. Cada pasta possui dois arquivos com os mesmos links:

- `README.pt-BR.md`: versão original e canônica.
- `README.md`: tradução para o inglês.

Vídeos e artigos indicam o idioma do conteúdo com 🇧🇷 (português) ou 🇺🇸 (inglês).

## Contribuição

Sugestões de novos bookmarks são bem-vindas, desde que respeitem os critérios de curadoria e organização do projeto. Consulte o [guia de contribuição](CONTRIBUTING.pt-BR.md) para o formato das entradas.

A skill [`create-bookmark`](.skills/create-bookmark/SKILL.md) ajuda a criar novos bookmarks: a partir de uma URL, ela extrai o título e a finalidade do recurso, sugere a pasta e o tópico adequados e escreve as descrições em português e inglês para revisão.

A skill [`search-bookmarks`](.skills/search-bookmarks/SKILL.md) responde a perguntas sobre a coleção, como "o que eu tenho sobre monitoramento self-hosted?" ou "vídeos em português sobre system design", buscando por necessidade, assunto, autor, tipo de mídia ou idioma.

Uma pesquisa de bookmarks é implementada em [cpzjunior.github.io](https://github.com/cpzjunior/cpzjunior.github.io).

## Licença

Este repositório está licenciado sob a [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

Você pode reproduzir, redistribuir, traduzir, adaptar e criar trabalhos derivados deste conteúdo, inclusive para fins comerciais, desde que forneça a devida atribuição.
