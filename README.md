# 🎬 Organizador Automático de Arquivos Audiovisuais

Automação desenvolvida em **Python** utilizando bibliotecas nativas (`pathlib` e `shutil`) para organizar diretórios de produção audiovisual e fotografia em segundos.

## 🎯 Problema Resolvido
Após diárias de gravação e cobertura de eventos, cartões de memória acumulam dezenas de arquivos brutos de vídeo (`.MP4`, `.MOV`), fotos RAW (`.ARW`, `.JPG`), captações de áudio (`.WAV`) e arquivos de projeto (Premiere, DaVinci Resolve, After Effects) misturados. Fazer essa triagem manualmente antes de iniciar a edição consome tempo operacional valioso.

## ⚙️ Como a Automação Funciona
1. **Leitura e Mapeamento:** O script varre o diretório alvo identificando a extensão de cada arquivo (ignorando letras maiúsculas ou minúsculas).
2. **Criação Dinâmica de Pastas:** Cria automaticamente a estrutura padrão de pós-produção (`01_Videos_Brutos`, `02_Fotos_RAW_e_Jpeg`, `03_Audios_e_Trilhas`, `04_Projetos_Edicao`, `05_Documentos_e_Roteiros`).
3. **Movimentação Segura:** Move cada arquivo para sua respectiva pasta de destino e exibe um relatório consolidado no terminal.

## 🛠️ Tecnologias Utilizadas
* **Python 3**
* **Pathlib & OS** (manipulação moderna de caminhos e diretórios)
* **Shutil** (movimentação segura de arquivos)

## 🚀 Como Executar
1. Clique no botão **Open in Colab** no topo do arquivo `organizador_midia.ipynb` para testar a demonstração simulada direto no navegador.
2. Para rodar localmente no Windows/Mac em uma pasta real, basta remover a etapa de simulação e alterar a variável `pasta_origem` para o caminho do seu diretório de gravação.
