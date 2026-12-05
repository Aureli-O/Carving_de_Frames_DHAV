# Carving de frames DHAV em imagem de disco

Ferramenta em Python (notebook Jupyter) que faz *file carving* de frames de vídeo no formato proprietário **DHAV**, usado por gravadores de CFTV (DVR/NVR). A partir de uma imagem bit a bit do disco (`.dd`), ela localiza, extrai, cataloga e documenta cada frame, preservando a integridade da evidência e a rastreabilidade da análise.

## O que a ferramenta faz

1. Recebe o caminho da imagem `.dd`.
2. Calcula o **SHA-256 da imagem antes da análise**.
3. Localiza **todas** as assinaturas `DHAV`.
4. Extrai tipo, câmera, sequência, tamanho e data/hora de cada cabeçalho.
5. Delimita cada frame **mesmo sem o rodapé** `dhav`.
6. Salva um `.dat` por frame, em pastas `CAM1`, `CAM2`, etc.
7. Nomeia os arquivos com sequência, câmera, data/hora e tipo.
8. Grava os metadados em um banco **SQLite**, com o nome e o hash da imagem.
9. Detecta imagem já analisada (pelo hash) e pergunta o que fazer.
10. Registra o início e o término da análise.

## Requisitos

- Python 3.12 (usa apenas a biblioteca padrão: `mmap`, `struct`/`int.from_bytes`, `hashlib`, `sqlite3`)
- Jupyter Notebook ou VS Code com a extensão Jupyter
- **ffmpeg 4.3 ou superior**, somente para a reconstrução do vídeo (prova final)

## Instalação

```bash
git clone <url-do-repositorio>
cd <pasta-do-repositorio>
pip install notebook
```

Instale o ffmpeg e confirme que ele está no PATH:

```bash
# Windows (PowerShell)
winget install Gyan.FFmpeg

ffmpeg -version
```

Depois de instalar, reinicie o terminal ou o VS Code para o PATH ser lido.

## Uso

1. Coloque a imagem do disco na mesma pasta do notebook, com o nome `img.dd`. Para outro caminho, altere a variável `IMAGEM` na primeira célula.
2. Abra o notebook `TrabFinalPython.ipynb`.
3. Execute as células em ordem (**Run All**). A célula final chama:

```python
hash_img = analisar(IMAGEM)
```

4. Se a imagem já tiver sido analisada, a ferramenta mostra o aviso abaixo. Responda `s` para reanalisar e sobrescrever os registros, ou qualquer outra tecla para cancelar.

```
reanalisar e sobrescrever? [s/N]
```

A imagem é aberta somente para leitura (`mmap.ACCESS_READ`) e nunca é modificada.

## Estratégias de carving

A ferramenta compara três formas de delimitar o fim de cada frame:

| Estratégia | Como funciona | Limitação |
|---|---|---|
| A: cabeçalho + tamanho | usa o campo de tamanho do cabeçalho | depende de o valor ser válido |
| B: cabeçalho + próximo cabeçalho | termina no próximo `DHAV` | serve como limite de segurança |

**Solução adotada:** o fim do frame é o **menor** entre *início + tamanho* e o *próximo DHAV*. Assim, um tamanho corrompido não engole o frame seguinte, e a ausência do rodapé não importa. Se o rodapé existir no fim do frame, ele é removido do `.dat`.

Para descartar falsos positivos (a sequência `DHAV` aparecendo por acaso dentro do payload), o cabeçalho só é aceito se a data/hora decodificada for válida.

## Estrutura do cabeçalho DHAV

| Offset | Tamanho | Campo |
|---|---|---|
| +0 | 4 bytes | assinatura `DHAV` |
| +4 | 1 byte | tipo do frame |
| +6 | 1 byte | canal (câmera, começando em 0) |
| +8 | 4 bytes | número de sequência (little-endian) |
| +12 | 4 bytes | tamanho total do frame (little-endian) |
| +16 | 4 bytes | data e hora, empacotadas em campos de bits |

A data e a hora são separadas com deslocamento (`>>`) e máscara (`&`).

## Saídas

```
saida/
├── CAM1/
│   └── 001041-CAM1-20170616-215512-TF252.dat
├── CAM2/
├── ...
├── CAM8/
└── analise.db
```

**Nome dos arquivos:** `SEQUENCIA-CAMn-AAAAMMDD-HHMMSS-TFtipo.dat`

**Banco `analise.db`:**

- `imagens`: hash SHA-256, nome da imagem, início e fim da análise, total de frames.
- `frames`: hash da imagem, arquivo gerado, sequência, câmera, tipo, tamanho, data/hora e offset na imagem.

Todas as consultas usam parâmetros (`?`), o que evita injeção de SQL.

## Exemplo de execução

```
[2026-12-05 09:03:31] inicio - img.dd
SHA-256: 4704e011060d0a05104a676e99c5f4ae743314c4d9b26033de0303b38924bf6a
350 cabecalhos DHAV localizados
[2026-12-05 09:03:35] fim - 350 frames recuperados
```

Consulta ao banco:

```sql
SELECT camera, COUNT(*) AS frames, MIN(data_hora), MAX(data_hora)
FROM frames
GROUP BY camera;
```

## Validação

Resultados obtidos com a imagem de teste, conferidos com os valores esperados:

| Item | Obtido | Esperado |
|---|---|---|
| Frames recuperados | 350 | 350 |
| Câmeras distintas | 8 | 8 |
| Período | 2017-06-16 21:55:12 a 21:55:23 | 16/06/2017, 21:55:12 a 21:55:23 |
| Codec | H.264, 1280x720 | H.264, 1280x720 |

**Prova final:** reconstrua o vídeo de uma câmera com o ffmpeg e confira se a data e a hora impressas na imagem coincidem com as decodificadas do cabeçalho.

```python
reconstruir(1)   # gera saida/video_CAM1.mp4
```

Se o ffmpeg não reconhecer o formato, force o demuxer:

```
ffmpeg -y -f dhav -i saida/CAM1.dhav -c copy saida/video_CAM1.mp4
```

## Cadeia de custódia

- O SHA-256 da imagem é calculado **antes** de qualquer análise e gravado no banco.
- A imagem é aberta somente para leitura.
- O início e o término de cada análise ficam registrados.
- A mesma imagem (mesmo hash) não é reanalisada sem confirmação.

## Limitações

- A decodificação da data assume o layout de bits descrito na atividade (ano, mês, dia, hora, minuto, segundo).
- O filtro de data válida pode descartar um cabeçalho legítimo com data corrompida.
- Frames fragmentados em áreas não contíguas do disco não são remontados.