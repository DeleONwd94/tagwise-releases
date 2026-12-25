# Tagwise: pontos fortes, pontos fracos e o que vem pela frente

Uma avaliação honesta do Tagwise na versão 1.2.0.7 (dezembro de 2026), com números de uso real e de um teste lado a lado com o MusicBrainz Picard. Serve para você decidir se o Tagwise é para você.

## Em uma frase

O Tagwise é um organizador de músicas para Windows que **identifica, corrige e organiza** uma coleção inteira com pouca intervenção, **sem nunca apagar uma música**, e que acerta muito quando as músicas estão nas fontes online. Ele ainda é novo: o aplicativo só roda no Windows, não tem assinatura digital e depende das fontes online para músicas raras.

## Pontos fortes

### 1. Acerta muito e erra pouco
- **Uso real, 13 dias, 27 mil músicas em NAS:** só **0,18%** das propostas precisaram de correção manual, e **99,7%** saíram com confiança 90 ou mais ([relatório de eficiência](RELATORIO_EFICIENCIA.md)).
- **Teste às cegas** (100 músicas sem tags e com nome `faixa_001`), Tagwise 1.2.0 contra Picard 3.0.6:

  | | Tagwise 1.2.0 | Picard 3.0.6 |
  |---|---|---|
  | Identificadas certas | 91 | 91 |
  | Identificadas erradas | **0** | 0 |
  | Álbum igual ao original | **77** | 52 |
  | Não identificadas | 9, deixadas de lado | 9, deixadas de lado |
  | Tempo | 3 min 40 s | 2 min 49 s |

  As 9 que nenhum dos dois reconheceu são as mesmas (8 brasileiras e uma que não está no AcoustID).
- **Teste normal** (músicas com tags): 100 de 100 certas em 2 min 36 s.

### 2. Seguro por padrão
- **Nunca apaga nem sobrescreve uma música.** Se o destino já existe, ele recusa ou guarda com "(2)".
- **Desfazer funciona:** 995 de 995 operações revertidas em uso real.
- **Na dúvida, não mexe:** o que não foi confirmado vai para revisão em vez de ir para a biblioteca com nome errado.
- No modo **Copiar**, os arquivos originais ficam intactos.

### 3. Faz mais que corrigir tags
- **Conferência pelo som:** compara o áudio com a prévia oficial de 30 segundos e avisa quando o nome bate mas o som não.
- **Qualidade:** aponta bitrate baixo, FLAC convertido de MP3, alta resolução falsa e arquivos corrompidos.
- **Álbuns:** mostra as faixas que faltam em cada álbum.
- **Capas e letras:** capas maiores que as do Picard no teste (mediana de 1000 px contra 500 px) e letras sincronizadas. O Picard não busca letras sem plugin.
- **Troca pela versão melhor** (organização automática): quando chega um FLAC de verdade de uma música que você tem em MP3, ele troca e guarda a antiga.

### 4. Fácil de usar
- Instalador, interface em português, inglês e espanhol, e três passos: **Analisar → Revisar → Organizar**.
- Funciona sem cadastro (Deezer, iTunes e MusicBrainz). Discogs, Last.fm e AcoustID são opcionais.
- Funciona com pastas de rede (NAS) e diminui o ritmo quando o computador está ocupado.

### 5. Privado e aberto
- Código aberto sob a licença GPL-3.0: [github.com/DeleONwd94/tagwise](https://github.com/DeleONwd94/tagwise).
- Sem telemetria. Suas músicas não saem do computador; só artista, título, álbum e, se você quiser, a impressão digital do áudio vão para as fontes.

## Pontos fracos

- **Aplicativo só para Windows.** No macOS e no Linux, só pelo modo servidor (Docker), no navegador. O Picard roda nos três.
- **Instalador sem assinatura digital.** O Windows mostra um aviso na primeira vez.
- **Sem plugins nem scripts**, como os do Picard.
- **Organização automática só no modo servidor.** Vigiar uma pasta (útil com apps de download, como o Aurral) exige a versão Docker, cuja imagem pública é recente.
- **Depende das fontes online.** Músicas regionais, independentes ou pouco divulgadas podem não estar no Deezer, no MusicBrainz nem no AcoustID. Nesses casos ficam para você revisar.
- **Mais lento que o Picard às cegas** (3 min 40 s contra 2 min 49 s em 100 músicas), porque confere mais coisas.
- **Grafias diferentes do mesmo artista** ("Black Eyed Peas" e "The Black Eyed Peas") ainda podem virar duas pastas.
- **Letras e álbuns incompletos:** em uso real, letras para 72% das músicas pesquisadas e álbuns identificados para 68,5%.
- **Fontes que mudam as regras:** a Last.fm passou a exigir assinatura Pro e o MusicBrainz limita pedidos. O Tagwise desliga a fonte com aviso e segue, mas a cobertura cai.
- **Notas das versões quase só em português.**

## O que pode melhorar

1. Aplicativo para macOS e Linux.
2. Assinatura digital do instalador.
3. Juntar grafias do mesmo artista ("The X" / "X", nomes estilizados).
4. Mais fontes de letras e de álbuns regionais ou deluxe.
5. Avisar quando um app de download baixa de novo uma música que já está na biblioteca.
6. Limpar notas antigas repetidas das versões anteriores.
7. Notas das versões também em inglês.

## Para quem é

| Bom para | Talvez não seja para |
|---|---|
| Quem tem uma coleção grande e bagunçada e quer resolver tudo de uma vez | Quem usa macOS ou Linux e não quer usar Docker |
| Quem quer capas, letras e alerta de qualidade junto com as tags | Quem quer controle fino com scripts e plugins (o Picard é melhor nisso) |
| Quem baixa músicas com frequência e quer uma pasta de entrada organizada | Quem precisa de plugins |
| Quem tem medo de perder arquivos: nada é apagado e tudo pode ser desfeito | Quem tem uma coleção quase toda de música rara ou independente |

## Conclusão

Para uma coleção comum, com músicas que existem nas lojas e serviços de streaming, o Tagwise é hoje **um dos jeitos mais completos e seguros de deixar tudo certo no Windows**. No teste às cegas, empatou com o Picard em acertos, acertou mais álbuns e não errou nenhuma identificação. Os pontos fracos são de alcance (aplicativo só para Windows, sem plugins, instalador sem assinatura), não de qualidade do resultado.

**Como foi medido:** uso real com números do banco local do app (sem telemetria); comparativo com 100 músicas (15 em português e 85 em inglês) rodadas nos dois apps com o mesmo AcoustID; rodadas de organização automática em dezembro de 2026. Nenhum dado pessoal foi incluído.

<sub>MusicBrainz Picard, Deezer, iTunes, MusicBrainz, Discogs, Last.fm, AcoustID, LRCLIB e Aurral pertencem aos seus respectivos donos. O Tagwise não é afiliado a esses serviços.</sub>
