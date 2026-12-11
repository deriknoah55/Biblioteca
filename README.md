# Biblioteca — catálogo pessoal

Aplicativo web progressivo (PWA), pensado para celular.

## Recursos
- Cadastro, edição e exclusão de livros.
- Capa por fotografia/arquivo de imagem (redimensionada para economizar espaço).
- Nota de 1 a 5 estrelas.
- Status: Quero ler, Lendo, Concluído e Pausado.
- Busca por título, autor, editora e gênero; filtros e ordenação.
- Estatísticas do acervo.
- Exportação e importação de backup JSON.
- Cache offline via Service Worker depois da primeira visita.

## Como usar
1. Hospede os arquivos desta pasta em um endereço HTTPS (por exemplo, GitHub Pages).
2. Abra o endereço no Chrome do Android.
3. Use o menu do Chrome > **Instalar app** ou **Adicionar à tela inicial**.
4. Abra pelo ícone. Os livros e capas ficam armazenados no navegador/dispositivo.

Também é possível abrir `index.html` diretamente para testar no computador, mas a instalação PWA e o funcionamento offline dependem de hospedagem HTTPS (ou localhost).

## Backup e transferência
Use o botão **Backup** para baixar `meu-acervo-biblioteca.json`. Use o botão **Importar** para selecionar um arquivo JSON de backup. Guarde o arquivo exportado em local seguro.

## Limitações desta versão
- Os dados ficam no armazenamento local do navegador; limpar os dados do navegador pode apagá-los.
- Não há sincronização automática entre dispositivos nem contas de usuário.
- As capas são escolhidas pelo usuário; não há busca automática por ISBN nesta versão.
- O limite prático de armazenamento depende do navegador e do dispositivo. Faça backups regulares.
