# Currículo Flex

Editor estático para criar versões de currículo, controlar seções e exportar o documento em PDF pelo navegador.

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
- Download direto de PDF textual usando jsPDF (texto selecionável).
- Confirmação imediata ao copiar o link e notificação flutuante.
- Prévia mobile com tipografia ampliada; o PDF mantém formato A4.

## Executar localmente

1. Baixe ou clone os arquivos.
2. Abra `index.html` no navegador. Para desenvolvimento, também pode usar a extensão Live Server do VS Code.
3. Edite os campos, informe o nome desejado em **Nome do arquivo PDF** e clique em **Baixar PDF**. O arquivo será baixado diretamente pelo navegador.

Não há etapa de compilação. O gerador de PDF jsPDF é carregado por CDN, portanto a exportação direta requer conexão com a internet. O restante do editor funciona localmente.

## Arquivos

- `index.html`: estrutura da interface.
- `styles.css`: estilos do editor, prévia e impressão A4.
- `app.js`: estado, persistência, seções, URL e exportação.

## Armazenamento e links

O estado atual é salvo localmente no navegador usando `localStorage`. O link copiado codifica o perfil e as seções no fragmento da URL; ao abri-lo, o estado é carregado na página. O fragmento não é enviado ao servidor, mas qualquer pessoa com o link pode decodificar os dados. **Não compartilhe links contendo informações pessoais ou sensíveis.** O link não sincroniza alterações futuras e não substitui backup.

Para abrir uma versão compartilhada em outro dispositivo, o estado codificado no link é suficiente. Depois de editar, o link deve ser copiado novamente.

## PDF

A exportação usa jsPDF para criar um PDF A4 com texto selecionável e download direto. O nome do arquivo é configurável. Confira o resultado antes de enviar, especialmente quebras de página e acentuação. A prévia mobile aumenta a tipografia apenas na tela; o PDF mantém dimensões A4.

## Limitações atuais / próximos passos

- Conteúdo das seções é texto livre; ainda não há campos estruturados para cada experiência ou projeto.
- A URL contém o conteúdo da versão e pode ficar longa.
- Não há login, sincronização na nuvem ou histórico de versões remoto.
- A exportação textual direta prioriza compatibilidade e seleção de texto; o layout ainda pode ser refinado com testes em diferentes leitores de PDF.
- O link compartilhado ainda codifica perfil e conteúdo na URL; não o utilize como link público sem revisar os dados incluídos.
- O link não é incorporado ao PDF para evitar expor dados pessoais ou adicionar conteúdo irrelevante ao currículo.
- Não há análise automática de descrição de vaga nem sugestões por ATS.
- A versão atual usa um currículo de exemplo; substitua os dados e revise as informações antes de candidatar-se.
