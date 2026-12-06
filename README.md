# Currículo Flex

Editor estático para criar versões de currículo, controlar seções, personalizar a aparência e exportar documentos PDF textuais.

## Funcionalidades

- Edição dos dados pessoais no cabeçalho.
- Seções editáveis com título e conteúdo em texto livre.
- Adicionar seções personalizadas.
- Ocultar/mostrar seções sem apagar seu conteúdo.
- Reordenar seções com os controles de seta.
- Remover seções da versão atual.
- Salvamento automático no `localStorage` do navegador.
- Criar uma nova versão a partir da atual.
- Codificar o estado da versão na URL (fragmento após `#`) e copiar o link.
- Nome de arquivo PDF personalizável.
- Download direto de PDF A4 com texto selecionável usando jsPDF.
- Controles de aparência: fonte, tamanho do texto, margens, espaçamento e paleta de cores.
- Prévia atualizada em tempo real conforme as configurações visuais são alteradas.
- Configurações visuais salvas junto com cada versão e incluídas no link codificado.

## Executar localmente

1. Baixe ou clone os arquivos.
2. Instale a biblioteca jsPDF uma única vez (é necessário internet apenas nesta etapa):

   ```bash
   npm install --no-save jspdf@2.5.2
   mkdir -p libs
   cp node_modules/jspdf/dist/jspdf.umd.min.js libs/jspdf.umd.min.js
   ```

3. Abra `index.html` no navegador. Para desenvolvimento, também pode usar a extensão Live Server do VS Code.
4. Edite os campos e ajuste **Aparência do PDF**. O documento é atualizado na prévia.
5. Informe o nome desejado em **Nome do arquivo PDF** e clique em **Baixar PDF**.

Depois de copiar `jspdf.umd.min.js` para `libs/`, a exportação não depende de CDN nem de conexão com a internet. Inclua esse arquivo no GitHub junto com o restante do projeto para que o GitHub Pages também consiga carregá-lo. Não é necessário manter `node_modules` no repositório.

## Arquivos

- `index.html`: estrutura da interface.
- `styles.css`: estilos do editor, controles de aparência e prévia A4.
- `app.js`: estado, persistência, seções, URL, prévia e exportação.
- `libs/jspdf.umd.min.js`: biblioteca local utilizada para gerar os PDFs (instalada conforme as instruções acima).

## Aparência e PDF

As configurações disponíveis são:

- **Fonte:** Arial/Helvetica, Times New Roman/Times ou Courier.
- **Texto principal:** 9 a 14 pt.
- **Margens:** compactas, normais ou amplas.
- **Espaçamento:** compacto, normal ou amplo.
- **Cores:** preto e branco, azul profissional ou cinza minimalista.

As opções são aplicadas tanto à prévia quanto ao PDF. O tamanho da página permanece A4 e o conteúdo é exportado como texto selecionável, não como uma imagem. As fontes escolhidas usam as famílias padrão incorporadas ao jsPDF; fontes externas como Roboto ou Inter exigiriam incorporar arquivos de fonte próprios.

O tamanho escolhido é aplicado ao texto principal. Títulos e nome recebem tamanhos proporcionais para preservar a hierarquia visual. Se o conteúdo não couber em uma página, a exportação cria páginas adicionais automaticamente. Revise o PDF antes de enviar, especialmente quebras de página e acentuação.

## Armazenamento e links

O estado atual é salvo localmente no navegador usando `localStorage`. O link copiado codifica o perfil, as seções, o nome do arquivo e as configurações visuais no fragmento da URL; ao abri-lo, o estado é carregado na página. O fragmento não é enviado ao servidor, mas qualquer pessoa com o link pode decodificar os dados. **Não compartilhe links contendo informações pessoais ou sensíveis.** O link não sincroniza alterações futuras e não substitui backup.

Para abrir uma versão compartilhada em outro dispositivo, o estado codificado no link é suficiente. Depois de editar, o link deve ser copiado novamente.

## Limitações atuais / próximos passos

- Conteúdo das seções é texto livre; ainda não há campos estruturados para cada experiência ou projeto.
- A URL contém o conteúdo da versão e pode ficar longa.
- Não há login, sincronização na nuvem ou histórico remoto de versões.
- A exportação textual direta prioriza compatibilidade e seleção de texto; o layout deve ser revisado em diferentes leitores de PDF.
- O link compartilhado codifica perfil e conteúdo na URL; não o utilize como link público sem revisar os dados incluídos.
- O link não é incorporado ao PDF para evitar expor dados pessoais ou adicionar conteúdo irrelevante ao currículo.
- Não há análise automática de descrição de vaga nem sugestões por ATS.
- Substitua os dados de exemplo e revise todas as informações antes de candidatar-se.
