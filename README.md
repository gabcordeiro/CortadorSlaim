# Cortador KORD (SLAIM)

Corta shorts verticais 9:16 das lives da SLAIM (produção no FL Studio + câmera) e monta clipes no beat.
Este repositório guarda as **versões publicadas** (aba *Releases*): o Cortador de cada PC olha aqui e
mostra "⬆ versão nova" quando sai uma.

## Instalar num PC novo
1. Instale o **Python 3.12** (python.org) marcando *Add python.exe to PATH*.
2. Baixe o `.zip` da última versão em **Releases** e extraia numa pasta fixa (ex.: `Desktop\Cortador`).
3. Copie de quem já usa: as pastas `fontes`, `marca` e `sons` e o `config.json` (posição da câmera/FL no OBS).
   As fontes não vêm no pacote (têm licença própria).
4. Rode `instalar.bat` uma vez. Com placa NVIDIA, rode também `instalar_gpu.bat` e `instalar_ia_audio.bat`.
5. Abra pelo `Cortador.bat`. Na primeira transcrição o Whisper baixa o modelo (~1,6 GB) para a pasta `modelos`.

## Atualizar
Automático: quando aparecer "⬆ versão nova" no topo, clique. Lives, cortes, marca, beats, sons seus e
config não são tocados.

## Publicar uma versão (só no PC do Gabriel)
`publicar_versao.bat 2026.12.21 "o que mudou"` (precisa do GitHub CLI logado: `gh auth login`).
