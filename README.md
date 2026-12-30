<p align="center">
  <img src="media/llx.gif" width="510" alt="Lilexus startup animation with flames rising behind the LLX logo">
</p>

<h1 align="center">Lilexus</h1>
<p align="center"><strong>Text, voice and screen sharing · Chat, voz e transmissão de tela</strong></p>
<p align="center"><a href="#english">English</a> · <a href="#portugues">Português</a> · <a href="#gallery">Gallery / Galeria</a></p>

## Downloads · 0.8.28

| Plataforma / Platform | Download | Como usar / Getting started |
| --- | --- | --- |
| **Windows · Atualizador** | [LilexusUpdater.exe](https://github.com/AlexWintersky/Lilexus/raw/refs/heads/main/downloads/LilexusUpdater.exe) | Guarde em uma pasta permanente e abra para instalar ou atualizar o cliente. / Save in a permanent folder and run to install or update. |
| **Windows** | [⬇ Baixar para Windows · EXE](https://github.com/AlexWintersky/Lilexus/raw/refs/heads/main/downloads/Lilexus.exe) | Abra o executável. / Run the client. |
| **Android 8+** | [⬇ Baixar para Android · APK](https://github.com/AlexWintersky/Lilexus/raw/refs/heads/main/downloads/Lilexus-Android.apk) | Instale o APK. / Install the APK. |
| **iPhone** | [Abrir no Safari / Open in Safari](https://lilexus.duckdns.org:8765/) | Voz em uma aba do Safari / Voice in a Safari tab |
| **Chromebook** | [⬇ Baixar para ChromeOS · ZIP](https://github.com/AlexWintersky/Lilexus/raw/refs/heads/main/downloads/Lilexus-Chromebook.zip) | Extraia e abra `Instalar.html`. / Extract and open `Instalar.html`. |

[Conferir downloads / Verify downloads · SHA-256](downloads/SHA256SUMS.txt)

**iPhone e Chromebook** · Também dá para [abrir o Lilexus](https://lilexus.duckdns.org:8765/) com o servidor online e HTTPS válido. Para chamadas no iPhone, mantenha o Lilexus em uma aba do Safari. O modo de app web pode suspender o microfone. No Chrome, escolha **Instalar**. O perfil opcional do iPhone é um atalho sem assinatura e não instala certificados.

**iPhone and Chromebook** · You can also [open Lilexus](https://lilexus.duckdns.org:8765/) when the server is online with trusted HTTPS. For calls on iPhone, use a Safari tab. Standalone web apps may lose microphone access in the background. In Chrome, choose **Install**. The optional unsigned iPhone profile adds a shortcut only.

## English

Lilexus continues **DiscordNexus**, a project created by **[Winter](https://github.com/AlexWintersky) and Aline**. It brings a Windows client and a self-hosted server together so a group can meet in a voice room, switch text channels and share a screen without leaving the call.

> **Closed source.** Only client downloads are distributed here. The server and source code remain private.

![Lilexus desktop showing text channels, reactions, voice controls and the member list](media/chat.png)

### From an invitation to a live session

1. **Join the group.** Use an invitation and a nickname as a guest, or sign in with an account. The interactive guide highlights the controls as you go.
2. **Set up your microphone.** The local calibration test measures room noise and speech to suggest a voice threshold. Adjust gain, noise suppression and echo cancellation without broadcasting the test to the room.
3. **Share a screen.** Choose whether to include the source audio. Lilexus keeps its own call audio out of the stream by default to prevent listeners from hearing themselves.

### How the stream reaches viewers

| Mode | Video delivery | Trade-off |
| --- | --- | --- |
| Server | The server sends a separate copy to each viewer. | Viewers do not relay video. Server upload grows with the audience. |
| Assisted P2P | A viewer who opts in can relay video to up to two others. | Reduces server upload but uses the relay’s bandwidth and may expose its IP address to peers. |

Voice stays on the server in both modes. If a peer relay fails, the server takes over video delivery.

<a id="portugues"></a>
## Português

O Lilexus dá continuidade ao **DiscordNexus**, projeto criado por **[Winter](https://github.com/AlexWintersky) e Aline**. Com o cliente para Windows e o servidor que o próprio grupo pode hospedar, dá para conversar por voz, alternar entre canais de texto e compartilhar a tela sem sair da chamada.

> **Código fechado.** Apenas os clientes estão disponíveis para download. O servidor e o código-fonte permanecem privados.

### Do convite à transmissão

1. **Entre na sala.** Use um convite e um apelido para entrar como convidado ou acesse sua conta. O guia interativo destaca os controles na própria interface.
2. **Ajuste o microfone.** A calibração mede o som ambiente e a sua fala para sugerir o limiar de ativação. O teste é local. Você pode ajustar ganho, supressão de ruído e cancelamento de eco sem transmitir o teste à sala.
3. **Compartilhe a tela.** Escolha se quer incluir o som da fonte. Por padrão, o áudio da chamada fica fora da transmissão para evitar que os participantes ouçam a própria voz de volta.

### Como a transmissão chega a quem assiste

| Modo | Distribuição do vídeo | Uso da conexão |
| --- | --- | --- |
| Servidor | O servidor envia uma cópia para cada espectador. | Quem assiste não repassa vídeo. O consumo de upload do servidor cresce com o público. |
| P2P assistido | Quem aceitar pode repassar o vídeo para até duas pessoas. | Poupa upload do servidor, mas usa a conexão de quem repassa e pode expor seu IP aos demais pares. |

Nos dois modos, a voz continua pelo servidor. Se o repasse falhar, o servidor assume a entrega do vídeo.

<a id="gallery"></a>
## Gallery / Galeria

### Sign in · Entrada

![Guest and account access with invitation field](media/login.png)

### Audio setup · Guia de áudio

![Interactive tutorial pointing to microphone selection](media/audio.png)

<details>
<summary>Microphone calibration · Calibração do microfone</summary>

![Local microphone test measuring ambient sound](media/calibration.png)

</details>

### Screen sharing · Compartilhamento de tela

<p align="center">
  <img src="media/share.png" width="39%" alt="Source and call audio controls">
  <img src="media/routes.png" width="59%" alt="Server and assisted P2P delivery diagrams">
</p>
