# H3 Studio

[English](./README.md) · [简体中文](./README.zh-Hans.md) · [繁體中文](./README.zh-Hant.md) · [日本語](./README.ja.md) · [Español](./README.es.md) · **Português (Brasil)** · [Русский](./README.ru.md) · [Tiếng Việt](./README.vi.md)

**Crie vídeos no Mac. Escreva um prompt ou divida o roteiro em cenas, confira o resultado, junte os clipes e baixe o vídeo. Após a instalação, a geração funciona offline e sem cobrança por tokens.**

**[Baixar para Mac · v1.2.0](https://github.com/daiwei02-wayne/H3-Studio/releases/download/v1.2.0/H3-Studio-1.2.0-macOS-arm64.dmg)** · [SHA-256](https://github.com/daiwei02-wayne/H3-Studio/releases/download/v1.2.0/H3-Studio-1.2.0-macOS-arm64.dmg.sha256) · [Notas da versão](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/v1.2.0) · [8 vídeos de exemplo](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/demo-videos) · [Alterações](./CHANGELOG.md) · [Comentários](https://github.com/daiwei02-wayne/H3-Studio/issues)

> **v1.2.0** · Instale as LoRAs desejadas entre as 8 em Modelos → Modelos de estilo. Texto para vídeo e Storyboard usam Original por padrão. Ao escolher um estilo, as palavras de ativação e a intensidade sugerida são aplicadas. A intensidade é ajustável. Todas as cenas mantêm o estilo ao serem geradas novamente.

> Se você usa a versão pública v1.0.6 ou anterior, aguarde o fim da fila, saia com ⌘Q e substitua o app manualmente. A partir da v1.0.7, no Mac, abra Sobre o H3 Studio → Verificar atualizações e selecione Atualizar agora quando houver uma nova versão. O download usa primeiro o Gitee e, em caso de falha, o GitHub. O app reinicia e mantém seus modelos, ajustes e vídeos.

Apple Silicon · macOS 27+ · MiniMax H3 8-bit S · TaoMate

Testado no M5 Max com 128 GB de memória unificada. Reserve 120 GB para a instalação padrão ou 180 GB para a completa, além de espaço para vídeos. O DMG não inclui os modelos.

> O aplicativo é gratuito e o código-fonte é privado. Baixe o DMG para instalar.

![H3 Studio · Texto para vídeo](./docs/images/generate.en.png)

**Idioma** — Escolha o idioma na instalação ou clique no globo no canto superior direito da área de trabalho. Em telas estreitas, apenas o ícone aparece. Por padrão, o app segue o idioma do macOS. Cada navegador da rede local lembra sua escolha. A troca preserva os prompts, apelidos e títulos dos vídeos.

## 8 vídeos de exemplo

| MP4 · 24 fps | MP4 · 24 fps |
|:---:|:---:|
| [![Nave espacial](./docs/images/demos/01-starship.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/01-starship.mp4)<br>[Nave espacial](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/01-starship.mp4) · 15.08 s · 1344 × 768 | [![Robôs](./docs/images/demos/02-mecha.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/02-mecha.mp4)<br>[Robôs](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/02-mecha.mp4) · 15.08 s · 1344 × 768 |
| [![Academia](./docs/images/demos/03-fitness.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/03-fitness.mp4)<br>[Academia](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/03-fitness.mp4) · 20.00 s · 768 × 1344 | [![Panorâmica](./docs/images/demos/04-dance-pan.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/04-dance-pan.mp4)<br>[Panorâmica](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/04-dance-pan.mp4) · 5.17 s · 1344 × 768 |
| [![Órbita](./docs/images/demos/05-dance-orbit.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/05-dance-orbit.mp4)<br>[Órbita](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/05-dance-orbit.mp4) · 5.17 s · 1344 × 768 | [![Aproximação](./docs/images/demos/06-dance-closeup.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/06-dance-closeup.mp4)<br>[Aproximação](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/06-dance-closeup.mp4) · 5.17 s · 1344 × 768 |
| [![Garça](./docs/images/demos/07-egret.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/07-egret.mp4)<br>[Garça](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/07-egret.mp4) · 5.17 s · 1344 × 768 | [![Raposa](./docs/images/demos/08-red-fox.jpg)](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/08-red-fox.mp4)<br>[Raposa](https://github.com/daiwei02-wayne/H3-Studio/releases/download/demo-videos/08-red-fox.mp4) · 5.17 s · 768 × 448 |

## SHA-256

```sh
cd ~/Downloads
shasum -a 256 -c H3-Studio-1.2.0-macOS-arm64.dmg.sha256
```

## Preparando componentes de execução

Arraste o aplicativo para "Aplicativos". Na primeira inicialização, selecione "Priorizar espelho nacional" e clique em "Baixar e instalar", cerca de 387 MB. Se a conexão falhar ou for muito lenta, o espelho será trocado, a transferência pode ser retomada após a pausa. Também é possível usar apenas o site original do GitHub.

Durante a instalação offline, clique em "H3 Studio → Exportar componentes offline..." no Mac instalado. Copie a pasta exportada para o novo Mac e, na página de inicialização, clique em "Instalação offline..." para selecioná-la. O aplicativo verifica o SHA-256 dos quatro arquivos. Os modelos devem ser preparados separadamente.

## Instalação e importação offline

No "Gerenciamento de modelos", selecione o padrão, completo ou personalizado. O modelo padrão tem cerca de 66,6 GB, recomenda-se reservar 120 GB. Para instalação completa, recomenda-se reservar 180 GB.

Por padrão, os recursos locais são validados primeiro e o espelho é usado para completar. O TaoMate prioriza o download do Mogu. Sem conexão, selecione "Apenas offline · Importar diretório existente" e aponte para o diretório completo do modelo. A troca de rosto também requer a preservação do source.zip e wheels associados. Mantenha os arquivos originais.

## Gerar o primeiro vídeo

No gerenciamento de modelos, clique em "Gerar vídeo de teste" ou acesse "Texto para vídeo" e selecione o exemplo "Raposa vermelha na neve". Recomenda-se usar 768 × 448, 3 segundos e clicar em enviar para gerar. Verifique o progresso na lista de tarefas e clique em visualizar ao concluir.

O prompt pode ser escrito na ordem: sujeito, cenário, ação, câmera, som. Por exemplo: lago ao amanhecer, uma garça-branca voando rente à água. Câmera estável acompanhando, com leves cantos de pássaros e som de água ao fundo.

A duração automática é uma estimativa. A duração fixa é convertida para o número de quadros permitido pelo modelo a 24 fps, 5 segundos podem resultar em 5,17 segundos. A duração máxima de um único segmento é de aproximadamente 15,08 segundos. Os comandos de importação reconhecem apenas os parâmetros de geração, não executam comandos.

## Storyboard

Cole o roteiro em Storyboard e confira o título, a ordem e a duração de até 24 cenas. Duas ou mais cenas são unidas automaticamente quando todas terminam com sucesso. Os originais numerados são mantidos.

0–4s | Névoa matinal   Garça-branca parada à beira d'água, a névoa se dissipa.<br>4–8s | Decolar   A garça abre as asas, ondulações surgem na água.

Na biblioteca, alterne entre vídeo e cenas. Baixe um MP4 ou o ZIP das cenas. Depois de gerar de novo, confira a versão e escolha “Substituir e unir”. As antigas ficam disponíveis. Repita cenas com falha ou una lotes antigos manualmente.

![H3 Studio · Storyboard](./docs/images/storyboard.en.png)

## Referência de personagem e troca de rosto

Use materiais com autorização e em conformidade com as licenças dos componentes. Para "Foto para vídeo", adicione de 1 a 9 fotos nítidas da mesma pessoa, insira ações e cenários, e selecione 20 ou 50 etapas. Para ativar a correção facial, instale o componente de troca de rosto, a foto original antes da correção será mantida.

Para "Troca de rosto", faça upload de um vídeo ou selecione um da Biblioteca. Em cenas com várias pessoas, especifique primeiro o tempo de referência e a posição alvo. Recomenda-se que as fotos cubram tanto a vista frontal quanto a lateral. Rostos pequenos, obstruídos ou giros rápidos podem afetar o resultado.

## Fila e Biblioteca

A estação de trabalho executa uma tarefa por vez. Filtre por status ou veja apenas suas próprias tarefas. Após cancelar, aguarde a atualização do status e reenvie. O administrador pode excluir tarefas concluídas, após confirmação, o registro e o diretório de saída associados serão excluídos permanentemente.

A Biblioteca permite visualização, download, pesquisa, renomeação, favoritos, arquivamento e restauração. O arquivamento mantém os arquivos. O administrador pode localizar, copiar arquivos ou caminhos de vídeo no Finder ou abrir o painel de compartilhamento do sistema.

## Compartilhar na LAN

Clique em "Compartilhamento LAN" no canto superior direito do host e selecione "Ativar compartilhamento". Clique em "Copiar endereço" e abra-o no navegador de um celular ou computador na mesma rede local. Visitantes podem enviar tarefas de vídeo, acompanhar o progresso do compartilhamento e baixar o vídeo final. Sem necessidade de instalar software.

Todas as tarefas compartilham uma única fila e são executadas em ordem. Desativar o compartilhamento desconecta imediatamente os visitantes, mas as tarefas já enviadas continuam em execução. Apenas o modo local mantém os prompts e os vídeos finais privados. As configurações de compartilhamento persistem até a próxima inicialização.

Membros da mesma sub-rede não precisam fazer login. Ative apenas em redes confiáveis, não mapeie para a internet pública. Após trocar de rede, selecione "Reverificar endereço". Se outros dispositivos não conseguirem conectar, verifique as permissões de rede do host, se os dispositivos estão na mesma sub-rede e as configurações de isolamento de convidados do roteador.

## Falhas e correções

Se o download do modelo for interrompido, retorne a "Gerenciamento de Modelos" para continuar, o aplicativo alternará automaticamente a fonte. Se a verificação falhar, verifique o espaço, a rede e o diretório selecionado. A instalação de componentes suporta importação offline de um diretório contendo python.tar.gz, ffmpeg, ffprobe e draw-things-cli.

Se o modelo não estiver disponível, verifique discos externos, caminhos de arquivo e espaço de armazenamento. Clique em "Aplicativo e Correção" para reconstruir o ambiente de execução. Se as ferramentas locais estiverem danificadas, substitua pelo mesmo aplicativo. As configurações do sistema permitem exportar um JSON de diagnóstico sem prompts, contas e caminhos de arquivos.

## Migrar, atualizar e desinstalar

Para mover modelos, copie primeiro o diretório de recursos completo, selecione a nova localização, valide e teste antes de processar os arquivos antigos. Alterar o diretório de obras não move as obras antigas, os registros de tarefas são diferenciados por diretório e modo de compartilhamento.

Ao fazer backup, mantenha as obras, modelos e a biblioteca de recursos do usuário em Application Support/H3 Studio. Ao desinstalar o aplicativo, conserve os dados acima. "Remover configurações de componentes locais" limpa apenas os componentes de execução e o cache de conversão. Antes da limpeza completa, confirme o conteúdo do diretório no Finder e faça um backup.

## Licença de componentes e regiões aplicáveis

O contrato da comunidade MiniMax H3 exclui regiões como Estados Unidos, União Europeia, Reino Unido e Coreia do Sul. Leia o contrato completo e a política de uso aceitável antes de usar ou fornecer serviços a terceiros. As instruções de conversão TaoMate e o NOTICE são fornecidos com o pacote.

FaceFusion e os diversos pesos têm licenças diferentes. HyperSwap utiliza ResearchRAIL, alguns pesos do InsightFace são limitados a pesquisa não comercial. O uso gratuito ainda deve respeitar as restrições de uso específico. A versão beta pública usa assinatura temporária e ainda não foi notariada pela Apple.

[MiniMax H3 License](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) · [Comentários](https://github.com/daiwei02-wayne/H3-Studio/issues)
