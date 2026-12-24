<p align="right"><b>Português</b> · <a href="USING-WITH-AURRAL.md">English</a></p>

# Usando o Tagwise com o Aurral

O [Aurral](https://docs.aurral.org/) baixa músicas (Soulseek, YouTube, torrents) e o Tagwise identifica, corrige e organiza. Os dois juntos funcionam bem: o Aurral traz as músicas e o Tagwise as coloca na biblioteca com o nome, as tags, a capa e a letra certos. **Recomendamos o uso**, mas com a configuração abaixo. Sem ela, o Aurral pode apagar arquivos que o Tagwise guardou.

Testado com o Aurral 3.5.x e o Tagwise 1.2.0.7.

## Por que precisa de cuidado

O Aurral cuida de tudo o que fica **dentro da pasta dele**. Três comportamentos importam:

1. **Ele apaga MP3/M4A para baixar de novo em FLAC.** Com "melhorar a qualidade automaticamente" ligado no perfil de qualidade, ele procura arquivos com perdas na pasta dele, baixa a versão melhor e **apaga a antiga**. Isso vale para qualquer subpasta, inclusive uma `_Revisar` ou `_Substituídas` que você tenha criado ali.
2. **Ele apaga pastas vazias.** Uma pasta de entrada (ex.: `_MOVER`) criada dentro da pasta do Aurral some quando fica vazia.
3. **Apagar à mão um arquivo que ele baixou faz ele baixar de novo.** Na próxima varredura ele percebe que o arquivo sumiu e coloca na fila outra vez.

As pastas marcadas como **somente leitura** no Aurral ficam de fora: ele lê, mas nunca apaga nem troca nada nelas.

## Configuração recomendada

```
pasta-de-musicas/
├── Aurral/          ← pasta do Aurral (downloads)
│   └── _MOVER/      ← entrada: o que você quer levar para a biblioteca
├── _Revisar/        ← FORA do Aurral
└── _Substituídas/   ← FORA do Aurral

Biblioteca/          ← destino do Tagwise, FORA do Aurral
```

### No Aurral
- [ ] **Biblioteca fora da pasta do Aurral**, e adicionada em **pastas somente leitura**. Assim ele sabe que a música já existe (não baixa de novo) e nunca mexe nela.
- [ ] **Não ligue o plugin "organizer"** (ou outro que mova arquivos). Quem organiza é o Tagwise.
- [ ] **Prioridade das fontes:** número **menor roda primeiro**. Para receber FLAC, coloque o Soulseek antes do YouTube.
- [ ] Se usar torrents: torrents sem seeds ficam parados e seguram a fila do Aurral. Ligue essa fonte só se precisar dela.
- [ ] Para descartar uma música baixada, use a opção de apagar do próprio Aurral. Apagar o arquivo à mão faz ele baixar de novo.

### No Tagwise
- [ ] **Destino:** a sua biblioteca, fora do Aurral.
- [ ] **Origem/pasta vigiada:** a `_MOVER` dentro do Aurral, ou a própria pasta do Aurral se quiser levar tudo.
- [ ] **Configurações → "Pasta para revisar e substituídas"** (modo servidor, 1.2.0.7 ou mais nova): uma pasta **fora** do Aurral. É ali que ficam `_Revisar` (músicas que precisam de você) e `_Substituídas` (versões antigas trocadas por FLAC). Se ficar vazio, elas ficam dentro da pasta vigiada, e o Aurral pode apagá-las.
- [ ] **Lixeira do Tagwise:** fora dessas pastas (o Tagwise recusa o contrário).

### No servidor/NAS
- [ ] **Monte a pasta-mãe** (`pasta-de-musicas/`) nos dois apps, não só a `_MOVER`. Como o Aurral apaga pastas vazias, uma pasta montada sozinha pode sumir. Montar a pasta-mãe também deixa o Aurral e o Tagwise verem os mesmos caminhos.
- [ ] Se a `_MOVER` precisar existir sempre, recrie-a com uma tarefa agendada (ex.: `mkdir -p` a cada 5 minutos).
- [ ] **Snapshots** (ZFS, Btrfs ou backup) na pasta do Aurral e na biblioteca. O Tagwise nunca apaga músicas, mas o Aurral apaga, e um snapshot permite voltar atrás.

## Fluxo do dia a dia

1. O Aurral baixa para a pasta dele.
2. Você move para a `_MOVER` o que quer guardar.
3. O Tagwise identifica, confere pelo som e organiza na biblioteca:
   - o que está certo vai para a biblioteca;
   - o que tem dúvida vai para `_Revisar`, fora do Aurral;
   - se chega um FLAC de verdade de uma música que já está em MP3/M4A, ele troca, e a antiga vai para `_Substituídas`.
4. Como a biblioteca está como somente leitura no Aurral, ele reconhece que a música já foi baixada e não baixa de novo.

## Versão Windows ou modo servidor

- **Windows:** a organização é feita quando você pede. Escolha a `_MOVER` (pode ser uma pasta de rede) como origem e a biblioteca como destino. Valem as mesmas regras: biblioteca e pastas de revisão fora do Aurral.
- **Modo servidor (Docker):** tem a organização automática, que vigia a `_MOVER` sozinha, e a configuração "Pasta para revisar e substituídas". Ainda não há imagem pública do modo servidor; por enquanto, só a versão Windows está para download.

## Se algo sumiu

- Procure primeiro em `_Revisar` e `_Substituídas`.
- Toda organização do Tagwise pode ser desfeita com o botão **Desfazer** na página da tarefa de organização.
- No Aurral, o registro do servidor (`aurral.log`) mostra as trocas de qualidade ("quality upgrade").

<sub>Aurral, Soulseek e YouTube pertencem aos seus respectivos donos. O Tagwise não é afiliado a esses serviços.</sub>
