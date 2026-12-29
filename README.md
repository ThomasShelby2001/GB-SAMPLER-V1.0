# GB Sampler V1.0 — Guia Completo de Funções

O **GB Sampler V1.0** é um console de áudio completo para DJs, locutores e apresentações ao vivo, reunindo disparador de vinhetas, player de músicas, efeitos independentes, gravação estéreo, suporte a Launchpad/MIDI e personalização visual avançada.

---

## 1. Sampler de Vinhetas (Bancos e Pads)
* **6 bancos independentes** com **49 pads por banco** (total de **294 espaços** para vinhetas).
* **Troca rápida de bancos** pelo mouse ou pelas teclas **F1 a F6**.
* **Mapeamento completo do teclado:** fileira superior (**1 a 0**), letras (**Q–P**, **A–Ç**, **Z–;**) e teclado numérico (**NUM1 a NUM9**), além do botão **STOP** (**Espaço** ou **Esc**) para interromper as vinhetas imediatamente.
* **Efeito "gaguejar" (stutter):** ao segurar o pad ou a tecla, a vinheta repete o início; ao soltar, ela toca normalmente.
* **Modos de disparo configuráveis:** *Toca até acabar*, *Loop* ou *Liga/desliga*, além da opção de ativar ou desativar o disparo com o mouse.
* **Gerenciamento rápido:** clique em um pad vazio para carregar um áudio ou clique com o **botão direito** para apagar a vinheta.
* **Salvamento automático local:** todas as vinhetas carregadas ficam salvas no banco interno do programa (IndexedDB) e continuam disponíveis ao reabrir o aplicativo.

---

## 2. Efeitos Gerais Exclusivos das Vinhetas
* **8 efeitos ao vivo** aplicados **somente nas vinhetas** (sem alterar o som da música):
  * **Eco**, **Reverb**, **Flanger**, **Chorus**, **Phaser**, **Pitch**, **Distorção** e **Tremolo**.
* **Controle prático:** ajuste arrastando com o mouse, clicando para ligar/desligar rapidamente, dando duplo clique para zerar ou usando o **scroll (rodinha) do mouse** (segure `Shift` para ajuste fino de 1 em 1%).

---

## 3. Mixer de Volumes, Monitoramento e MIDI Learn
* **Faders individuais** de volume para cada banco (**B1 a B6**) + controle **Master (MST)**.
* **Controle pelo scroll do mouse** e duplo clique para restaurar o volume em 100%.
* **Aprender MIDI (botão direito):** clique com o botão direito em qualquer controle de **Efeitos gerais das vinhetas** ou em qualquer **fader de volume** para vincular diretamente a um knob ou fader da sua controladora MIDI — os vínculos ficam salvos automaticamente.
* **Monitoramento visual ao vivo:** medidores VU LED estéreo nas laterais da área da logo, analisadores de espectro separados (música e vinhetas), relógio em tempo real e indicador de CPU / temperatura (°C).

---

## 4. Player de Músicas com Efeitos Independentes
* **Lista de músicas (Playlist):** adicione faixas individuais ou pastas inteiras de áudio.
* **Controles completos:** reproduzir/pausar, parar tudo, navegar pela lista sem interromper a faixa atual (**↑ / ↓**), barra de progresso (seek), duração das faixas, avanço automático para a próxima música e botão para limpar a lista.
* **5 efeitos exclusivos da música** (não afetam as vinhetas): **Grave**, **Médio**, **Agudo**, **Filtro** e **Pitch**, também controláveis pelo arraste ou scroll do mouse.

---

## 5. Deck de Gravação Estéreo Ao Vivo
* Grava simultaneamente **as músicas + as vinhetas com efeitos** em tempo real.
* **Temporizador de início:** 0s, 3s, 5s ou 10s.
* **Qualidade ajustável:** Baixa (64 kbps), Média (128 kbps) ou Alta (256 kbps).
* **Salvamento flexível:** escolha uma pasta para gravar automaticamente ou baixe o arquivo direto pelo botão de download.
* Botão de atalho **REC** acessível também diretamente no painel do player.

---

## 6. Integração com Launchpad e Controladoras MIDI
* Conexão direta via **Web MIDI (USB)** e **Modo Virtual** para testar os pads direto na tela.
* Compatível com mais de **50 modelos** (Novation Launchpad, Akai APC/MPC/MPK, Ableton Push, Maschine, Pioneer, etc.) + modo **Grade Personalizada** (defina colunas e linhas livres).
* **Personalização completa dos pads:** conecte qualquer botão do Launchpad a qualquer tecla do aplicativo, botão **STOP**, troca de bancos (**B1–B6**) ou controles do player, além de escolher cores LED RGB e arrastar pads para trocar de posição no modo **Editar pads**.
* **MIDI Learn integrado** e modo de teste visual dos pads/LEDs.

---

## 7. Importação Inteligente e Backup / Restauração
* **Importação em massa nos pads vazios:** importe uma pasta inteira (distribuída automaticamente pelos 6 bancos) ou vários arquivos apenas no banco atual.
* **Importação de banco de dados mantendo as mesmas teclas:** lê pastas completas e arquivos de banco/keymap (`.wsk`, `.json`, `.xml`, `.ini`, `.csv`, `.txt`, `.zip`, etc.) ou arquivos nomeados com a tecla (ex.: `Q - vinheta.mp3`).
  * Separa automaticamente os números da fileira superior (**1 a 0**) dos números do teclado numérico (**NUM1 a NUM9**).
  * Exibe **prévia detalhada** antes de importar e permite apontar a pasta de áudios separadamente se necessário.
* **Backup e Restauração:** exporta todas as vinhetas e ajustes dos 6 bancos em um único arquivo `.json` para guardar ou restaurar em outro momento.

---

## 8. Personalização Visual e Persistência Total
* **50 temas prontos** com miniaturas em tempo real (incluindo estilos fiéis de **Windows XP, Vista, 7, 8, 10 e 11**).
* **Tema Personalizado por imagem:** envie qualquer foto ou papel de parede e o programa extrai automaticamente uma paleta de cores harmoniosa, com prévia ao vivo antes de aplicar.
* Opção de **pintar os pads conforme o tema** ou manter as cores padrão (além de botão para resetar os pads a qualquer momento).
* **6 estilos próprios para a janela de Configurações:** Windows XP, Vista, 7, 8, 10 e 11.
* **Papel de parede / Logo do DJ:** adicione ou remova sua imagem na área de destaque superior.
* **Letreiro LED animado:** edite o texto livremente e combine **50 temas de cores** com **50 fontes** diferentes.
* **Memória completa:** todas as suas escolhas (tema principal, cores dos pads, tema das configurações, letreiro, áudio e MIDI) são salvas automaticamente e restauradas exatamente como você deixou ao abrir o programa novamente.
