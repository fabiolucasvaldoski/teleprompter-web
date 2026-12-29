# Teleprompter Web

Aplicativo estático de leitura e gravação local. Não contém roteiros, listas, credenciais ou dados pessoais. Sem bibliotecas externas, analytics, upload ou backend. Utiliza `getUserMedia`, `MediaRecorder` e Web Share/Downloads. 4K/Full HD são preferências de captura; o app exibe resolução real. O roteiro pode ser iniciado por fragmento `#p=<JSON URI-encoded>` (lido localmente e removido da barra), ou manualmente com texto. Não compartilhe o link com fragmento de um roteiro privado. Confirme a exportação em Arquivos antes de fechar a página. Nenhum arquivo é enviado automaticamente para iCloud.


## v1.1 — encerramento confiável
Stop interrompe leitura e indicador imediatamente, bloqueia nova gravação durante finalização, aguarda os dados finais e o evento `stop`, desliga tracks e exibe arquivo salvável. Em caso de falha, tenta novamente e usa watchdog; se houver dados mas sem confirmação de finalização, sinaliza arquivo parcial. MIME normalizado antes do compartilhamento. Modo técnico cria vídeo sintético local em baixa resolução, sem câmera ou dados privados. Testes simulados: stop normal, retry, evento ausente com dados, saída vazia; nenhum falso estado de gravação. O teste de dispositivo Safari deve confirmar a qualidade real e o compartilhamento no iCloud.


## v1.2
Ajuste de fonte (20–60 px), espaçamento entre letras (-1 a 4 px), altura de linha (1,15–2) e velocidade. Preferências de leitura ficam apenas no dispositivo; roteiro/número não são persistidos nesse armazenamento. Cartão com número reservado exibe `#NN` no título, número bloqueado e exporta automaticamente `#NN.mp4` ou extensão real do navegador. A pasta de destino é escolhida na exportação do Safari, não há upload automático.
