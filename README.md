# Laboratório de Criptografia de Arquivos — DIO

Projeto desenvolvido como exercício prático de cibersegurança da DIO. O objetivo é estudar, em uma máquina virtual Kali Linux isolada, o fluxo de criptografia e recuperação de um arquivo de teste usando Python e a biblioteca `pyaes`.

> **Atenção:** os scripts removem arquivos durante o processo. Use somente uma máquina virtual descartável, sem pastas compartilhadas, e arquivos criados especificamente para o laboratório. Não use arquivos pessoais ou dados importantes. Este exercício não deve ser executado em computadores ou sistemas de terceiros.

## Arquivos

- `encrypter.py`: lê `teste.txt`, remove o original e grava os dados transformados em `teste.txt.ransomwaretroll`.
- `decrypter.py`: lê `teste.txt.ransomwaretroll`, remove esse arquivo e grava o conteúdo recuperado em `teste.txt`.
- `Captura de tela ...png`: registros visuais do desenvolvimento e da execução no laboratório.

## Requisitos

- Kali Linux em uma máquina virtual isolada;
- Python 3;
- biblioteca `pyaes`, instalada em um ambiente virtual Python.

## Fluxo demonstrado

O exercício demonstra a leitura e a gravação de arquivos binários, o uso de uma operação AES em modo CTR e a recuperação dos dados com a mesma chave. O arquivo de entrada e os nomes de saída estão definidos diretamente nos scripts.

## Observações técnicas

A chave está fixa no código e serve apenas para o exercício. O modo CTR, por si só, não autentica os dados: não detecta se o conteúdo criptografado foi alterado. Portanto, este projeto é uma demonstração educacional, não uma ferramenta para proteger informações reais.

## Melhorias futuras

- documentar o ambiente virtual e a dependência usada;
- registrar capturas de tela com legendas e ordem de execução;
- explicar os conceitos de criptografia simétrica, modo CTR e gerenciamento de chaves;
- discutir medidas defensivas, como backups offline, princípio do menor privilégio e monitoramento de alterações em arquivos.

## Créditos

Desafio de cibersegurança da Digital Innovation One (DIO). Projeto desenvolvido para fins educacionais em laboratório controlado.
