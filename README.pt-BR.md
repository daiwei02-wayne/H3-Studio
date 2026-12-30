# H3 Studio

[English](./README.md) · [简体中文](./README.zh-Hans.md) · [繁體中文](./README.zh-Hant.md) · [日本語](./README.ja.md) · [Español](./README.es.md) · **Português (Brasil)** · [Русский](./README.ru.md) · [Tiếng Việt](./README.vi.md)

<!-- windows-start -->
**[Windows x64 · 0.1.1 · EXE](https://github.com/daiwei02-wayne/H3-Studio/releases/download/windows-v0.1.1/H3-Studio-0.1.1-Windows-x64.exe)** · [SHA-256](https://github.com/daiwei02-wayne/H3-Studio/releases/download/windows-v0.1.1/H3-Studio-0.1.1-Windows-x64.exe.sha256) · [Windows 0.1.1](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/windows-v0.1.1)

Instalador on-line · Baixe os componentes no gerenciador de modelos para gerar off-line.
<!-- windows-end -->

**Crie vídeos no Mac. Escreva um prompt ou divida o roteiro em cenas, confira o resultado, junte os clipes e baixe o vídeo. Após a instalação, a geração funciona offline e sem cobrança por tokens.**

**[Baixar para Mac · v2.1.1](https://github.com/daiwei02-wayne/H3-Studio/releases/download/v2.1.1/H3-Studio-2.1.1-macOS-arm64.dmg)** · [SHA-256](https://github.com/daiwei02-wayne/H3-Studio/releases/download/v2.1.1/H3-Studio-2.1.1-macOS-arm64.dmg.sha256) · [Notas da versão](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/v2.1.1) · [8 vídeos de exemplo](https://github.com/daiwei02-wayne/H3-Studio/releases/tag/demo-videos) · [Alterações](./CHANGELOG.md) · [Comentários](https://github.com/daiwei02-wayne/H3-Studio/issues)

> **v2.1.1** · Instale a análise de vídeo ou a troca de rosto separadamente. O Mac recebe atualizações por um canal próprio com assinatura digital.

> Se uma versão anterior impedir a atualização por causa de tarefas pausadas, aguarde o fim das operações ativas, saia com ⌘Q e substitua o aplicativo com o novo DMG. Não é preciso cancelar tarefas nem apagar dados.

Apple Silicon · macOS 27+ · MiniMax H3 8-bit S · TaoMate

Testado no Mac M5 Max com 128 GB de memória unificada. Reserve 120 GB para a instalação básica ou 180 GB para os modelos mais usados, além de espaço para os vídeos. Os modelos são baixados separadamente.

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
shasum -a 256 -c H3-Studio-2.1.1-macOS-arm64.dmg.sha256
```

## Preparando componentes de execução

Arraste o app para Aplicativos e instale os componentes de execução (cerca de 387 MB). Por padrão, a interface em chinês dá preferência aos espelhos na China e os demais idiomas usam o GitHub.

Durante a instalação offline, clique em "H3 Studio → Exportar componentes offline..." no Mac instalado. Copie a pasta exportada para o novo Mac e, na página de inicialização, clique em "Instalação offline..." para selecioná-la. O aplicativo verifica o SHA-256 dos quatro arquivos. Os modelos devem ser preparados separadamente.

## Instalação e importação offline

Vídeos a partir de texto ou storyboard exigem MiniMax H3 (cerca de 66,6 GB). Para vídeos de personagens, instale também o Ref2VA. A troca de rosto e a análise de vídeo podem ser instaladas separadamente.

Instale de uma vez os modelos de vídeo, referência, troca de rosto e análise ou baixe e importe um de cada vez. LoRAs de estilo são opcionais.

Importe a pasta local para usar os arquivos após verificação. Remover desfaz o vínculo. Só arquivos baixados pelo app podem ser excluídos.

## Estilos e laboratório de modelos

Instale as LoRAs desejadas entre as 8 em Modelos → Modelos de estilo. Texto para vídeo e Storyboard usam Original por padrão. Ao escolher um estilo, as palavras de ativação e a intensidade sugerida são aplicadas. A intensidade é ajustável. Todas as cenas mantêm o estilo ao serem geradas novamente.

O laboratório vem desativado. Somente o aplicativo de desktop permite ativá-lo nas configurações e instalar os 11 modelos experimentais sob demanda em Modelos → Estilos. Enquanto estiver ativo, os visitantes da rede local também podem usar os modelos instalados. Ao desativar, novos usos ficam bloqueados e os arquivos, tarefas e vídeos são mantidos.

Pasta e fonte são comuns. O chinês prioriza espelhos na China e os demais idiomas os sites originais. Mudar a pasta não move arquivos.

## Gerar o primeiro vídeo

Em Texto para vídeo, escolha “Raposa-vermelha na neve” e gere o vídeo. O padrão é 1344 × 768, ou 768 × 1344 se você indicar 9:16. A escolha manual tem prioridade. Para conferir a instalação, gere um vídeo de teste em Modelos.

O prompt pode ser escrito na ordem: sujeito, cenário, ação, câmera, som. Por exemplo: lago ao amanhecer, uma garça-branca voando rente à água. Câmera estável acompanhando, com leves cantos de pássaros e som de água ao fundo.

A duração automática é uma estimativa. A duração fixa é convertida para o número de quadros permitido pelo modelo a 24 fps, 5 segundos podem resultar em 5,17 segundos. A duração máxima de um único segmento é de aproximadamente 15,08 segundos.

Limpar apaga apenas a descrição. Redefinir mantém o texto, restaura o modo Refinado de 50 etapas, o estilo original e os demais padrões, e usa a descrição para estimar a duração e escolher a proporção.

## Análise de cenas

Baixe ou importe o Qwen3.8-27B MLX em Modelos. Escolha 4 bits (16,1 GB) ou 8 bits (29,5 GB). A primeira instalação do ambiente de análise requer internet.

Escolha um MP4 ou MOV de até 2 GB do disco ou da biblioteca, selecione a profundidade e envie à fila. O modo rápido dá uma prévia e o detalhado revisa a ação e os movimentos da câmera.

Abra o resultado na fila e confira os prompts nos quadros-chave. Divida, junte ou reanalise planos. Exporte em Markdown, salve o roteiro ou importe no editor. Excluir a tarefa remove a cópia de entrada e os quadros-chave.

## Roteiros

Em Roteiros, crie um roteiro ou importe um arquivo TXT ou Markdown em UTF-8. Filtre por tipo ou pesquise por título e texto. O limite é de 100.000 caracteres. Clique em Salvar roteiro ao terminar.

Vídeos de texto e retrato aceitam 6.000 caracteres. Storyboards e séries aceitam textos longos. Séries iniciam um novo projeto. Só Roteiros altera ou exclui originais. As cópias são independentes. Os primeiros exemplos de texto para vídeo também definem resolução, duração e passos.

Sem isolamento, visitantes podem ler todos os roteiros e editar ou excluir apenas os próprios. O Mac pode gerenciar todos os roteiros sem mudar a autoria. Com o isolamento ativado, cada pessoa só pode ver e gerenciar os próprios roteiros.

Ao desativar a biblioteca, os visitantes também não poderão importar nem salvar roteiros nela.

## Séries e recursos vinculados

Na biblioteca, crie uma personagem chamada Ana e adicione uma foto nítida só dela. Crie um projeto de série e digite estas três linhas.

```text
【镜头1】3秒
人物 = @Ana
Ana se vira junto à janela.
```

Analise o roteiro, confira os vínculos e teste um plano antes de enviar a sequência. Exporte o projeto para levar o roteiro, os recursos e os vídeos existentes a outro Mac.

## Storyboard

O roteiro aceita até 100.000 caracteres. Cada capítulo pode começar em zero. Cenas acima de 15,08 s são divididas automaticamente. Adicione, renomeie, reordene, divida ou una capítulos. Ao concluir as cenas, o vídeo completo é montado e os originais numerados são mantidos. Na biblioteca, você pode acessar e baixar cada capítulo.

0–4s | Névoa matinal   Garça-branca parada à beira d'água, a névoa se dissipa.<br>4–8s | Decolar   A garça abre as asas, ondulações surgem na água.

Na biblioteca, alterne entre vídeo e cenas. Baixe um MP4 ou o ZIP das cenas. Depois de gerar de novo, confira a versão e escolha “Substituir e unir”. As antigas ficam disponíveis. Repita cenas com falha ou una lotes antigos manualmente.

![H3 Studio · Storyboard](./docs/images/storyboard.en.png)

## Capítulos para roteiros longos

Coloque o título em uma linha e o tempo e a ação na seguinte. É possível ajustar as divisões depois. Uma cena de 40 segundos vira três clipes. Ajuste a ação em cada um, pois os cortes podem ficar visíveis.

```text
Chapter 1 – Partida
0–40s | Um trem segue o rio até o vale.
Chapter 2 – Chegada
0–5s | Uma viajante acena na plataforma.
```

Não há mais limite de 24 cenas nem duração total fixa. Cada envio aceita 32 MiB, contando o texto compartilhado uma vez por cena. Se necessário, envie por capítulos. Cada lote gera um vídeo separado.

## Referência de personagem e troca de rosto

Use de 1 a 9 fotos autorizadas da mesma pessoa. A correção facial é automática quando disponível e preserva o original. Desative nos ajustes avançados.

Envie um vídeo ou escolha um da biblioteca. A região do rosto usa 512 × 512 e a restauração vem desativada. Se houver várias pessoas, escolha o quadro e a posição do rosto. Rostos pequenos, obstruções e giros rápidos podem afetar o resultado.

## Fila e Biblioteca

Apenas uma tarefa é executada por vez. No app, arraste para reordenar ou use ⋯ para ajustar a prioridade ou cancelar. Pause uma tarefa, um grupo ou toda a fila. Ao pausar imediatamente, o clipe atual é refeito na retomada. As pausas persistem após reiniciar. Retomar tudo mantém as pausas individuais.

A Biblioteca permite visualização, download, pesquisa, renomeação, favoritos, arquivamento e restauração. O arquivamento mantém os arquivos. O administrador pode localizar, copiar arquivos ou caminhos de vídeo no Finder ou abrir o painel de compartilhamento do sistema.

## Compartilhar na LAN

No app, abra Configurações → Compartilhamento. Configure Isolar usuários antes de ativar Compartilhar na LAN. Clique em Copiar endereço. Navegadores da mesma sub-rede podem enviar tarefas, ver e baixar vídeos permitidos. Só o app para Mac oferece controles de administração.

Escolha páginas e envios em Recursos para visitantes. Novas páginas comuns vêm ativadas. Somente o anfitrião administra o sistema. Os visitantes sempre podem abrir a página Sobre. Só o aplicativo para Mac pode verificar e instalar atualizações.

> **Isolamento de usuários** · Quando ativado, o anfitrião e cada visitante veem apenas suas próprias tarefas, vídeos, séries, recursos e roteiros. Desative para compartilhar. Compartilhamento e isolamento começam desativados. Limpar cookies ou trocar de navegador cria uma nova identidade.

Membros da mesma sub-rede não precisam fazer login. Ative apenas em redes confiáveis, não mapeie para a internet pública. Após trocar de rede, selecione "Reverificar endereço". Se outros dispositivos não conseguirem conectar, verifique as permissões de rede do host, se os dispositivos estão na mesma sub-rede e as configurações de isolamento de convidados do roteador.

## Falhas e correções

Se o download do modelo for interrompido, retorne a "Gerenciamento de Modelos" para continuar, o aplicativo alternará automaticamente a fonte. Se a verificação falhar, verifique o espaço, a rede e o diretório selecionado. A instalação de componentes suporta importação offline de um diretório contendo python.tar.gz, ffmpeg, ffprobe e draw-things-cli.

Importe a pasta local para usar os arquivos após verificação. Remover desfaz o vínculo. Só arquivos baixados pelo app podem ser excluídos.

## Migrar, atualizar e desinstalar

Em Configurações, clique em Alterar ao lado de Diretório de projetos, salve e reinicie. Cada pasta tem seu próprio histórico. Alternar o compartilhamento mantém os registros. Os arquivos originais ficam onde estão. Para mover modelos, copie a pasta inteira, selecione o novo local e verifique os arquivos.

Ao fazer backup, mantenha as obras, modelos e a biblioteca de recursos do usuário em Application Support/H3 Studio. Ao desinstalar o aplicativo, conserve os dados acima. "Remover configurações de componentes locais" limpa apenas os componentes de execução e o cache de conversão. Antes da limpeza completa, confirme o conteúdo do diretório no Finder e faça um backup.

## Licença de componentes e regiões aplicáveis

O contrato da comunidade MiniMax H3 exclui regiões como Estados Unidos, União Europeia, Reino Unido e Coreia do Sul. Leia o contrato completo e a política de uso aceitável antes de usar ou fornecer serviços a terceiros. As instruções de conversão TaoMate e o NOTICE são fornecidos com o pacote.

FaceFusion e os diversos pesos têm licenças diferentes. HyperSwap utiliza ResearchRAIL, alguns pesos do InsightFace são limitados a pesquisa não comercial. O uso gratuito ainda deve respeitar as restrições de uso específico. Esta versão usa assinatura temporária e ainda não foi notariada pela Apple.

[MiniMax H3 License](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) · [Comentários](https://github.com/daiwei02-wayne/H3-Studio/issues)
