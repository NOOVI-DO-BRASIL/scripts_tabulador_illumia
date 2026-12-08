# TELAS DE TABULAÇÃO – OPERAÇÕES ILLUMIA (SKY)

## 1. Sobre o projeto

Este repositório contém os scripts JavaScript (`.js`) responsáveis pela estilização, personalização e implementação de comportamentos dinâmicos das telas de tabulação utilizadas no atendimento de chamadas de voz da operação Illumia (Sky).

Os scripts são disponibilizados por meio de um repositório público no GitHub e distribuídos diretamente via [jsDelivr](https://www.jsdelivr.com/), uma CDN (Content Delivery Network) que permite o carregamento dos arquivos sem a necessidade de manter um servidor próprio para hospedagem.

**Importante:** Este repositório contém exclusivamente os scripts JavaScript. Os arquivos HTML que compõem a estrutura das telas são mantidos em um repositório separado.

Para acessar os arquivos HTML, consulte:

- **Bitbucket – Armazenamento das telas HTML:** https://bitbucket.org/bettaps/telas_tabulador_illumia/src/main/

## 2. Repositórios dos scripts

O código-fonte dos scripts é mantido em dois repositórios remotos, cada um com uma finalidade específica:

| Ambiente | Plataforma | Finalidade |
|---|---|---|
| **Produção** | [GitHub](https://github.com/NOOVI-DO-BRASIL/scripts_tabulador_illumia) | Disponibilização pública dos scripts para consumo via CDN. |
| **Armazenamento de código** | [Bitbucket](https://bitbucket.org/bettaps/telas_tabulador_illumia.scripts/src) | Armazenamento privado do código-fonte e manutenção do projeto. |

## 3. Distribuição dos scripts

Os arquivos JavaScript utilizados pelas telas são disponibilizados publicamente por meio do jsDelivr, utilizando o repositório do GitHub como origem.

Dessa forma, as aplicações que consomem os scripts podem acessá-los diretamente por suas respectivas URLs, sem a necessidade de realizar o download ou hospedar os arquivos em uma infraestrutura própria.

**Exemplo de URL de distribuição:**

```text
https://cdn.jsdelivr.net/gh/NOOVI-DO-BRASIL/scripts_tabulador_illumia@main/caminho/do/arquivo.js
```

> **Observação:** O exemplo utiliza a branch `main`. O caminho do arquivo deve ser ajustado conforme sua localização no repositório.

## 4. Manutenção e publicação

Sempre que houver qualquer modificação nos scripts, é necessário atualizar **os dois repositórios remotos**, respeitando suas respectivas finalidades:

1. Realizar as alterações necessárias no código-fonte.
2. Publicar as alterações no repositório privado do Bitbucket.
3. Publicar as mesmas alterações no repositório público do GitHub, garantindo a atualização da versão disponibilizada em produção via CDN.
4. Verificar se os arquivos publicados estão acessíveis e se as alterações foram aplicadas corretamente.

Caso as alterações também envolvam a estrutura ou o conteúdo das telas HTML, consulte o repositório específico das telas e siga seu respectivo processo de manutenção e publicação.

## 5. Atenção

**É obrigatório manter os dois repositórios de scripts sincronizados.**

O GitHub é utilizado como origem para distribuição dos scripts em produção. Portanto, atualizar somente o Bitbucket não disponibiliza as alterações para as aplicações que consomem os arquivos via jsDelivr.

Da mesma forma, manter alterações apenas no GitHub compromete a consistência do código-fonte armazenado no Bitbucket. **Sempre que houver uma publicação, certifique-se de que ambos os repositórios estejam atualizados.**

Lembre-se de que os arquivos HTML são mantidos separadamente e possuem seu próprio processo de armazenamento e publicação na NICE CXone.