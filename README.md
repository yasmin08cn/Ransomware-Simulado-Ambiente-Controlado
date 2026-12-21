# 🛡️ Simulação de Ransomware em Python (Projeto Educacional)

> **Aviso:** Este projeto foi desenvolvido exclusivamente para fins educacionais em ambiente 100% controlado e isolado. O objetivo é compreender o funcionamento de ransomwares na prática para melhor nos defendermos deles.

## 📌 Sobre o Desafio
Como parte do desafio prático da DIO, implementei uma simulação de **Ransomware** em Python utilizando criptografia simétrica com a biblioteca `cryptography.fernet`.

O projeto demonstra na prática:
- Geração de uma chave criptográfica e armazenamento em arquivo (`chave.key`).
- Criptografia de arquivos de teste dentro de uma pasta controlada (`test_files`).
- Criação de uma mensagem de "resgate" fictícia (`LEIA ISSO.txt`).
- Processo reverso de **descriptografia** para restaurar os arquivos originais.

## ⚙️ Tecnologias Utilizadas
- **Python 3**
- **Cryptography (Fernet):** Criptografia simétrica autenticada.
- **OS:** Manipulação de diretórios e arquivos.

## 📂 Estrutura do Projeto

```text
projeto-ransomware-keylogger/
│
├── ransomware.py
├── descriptografar.py
├── chave.key
├── LEIA ISSO.txt
├── test_files/
│   ├── senhas.txt
│   └── dados_confidenciais
└── images/
    └── resultado-terminal.jpeg
```

## 🚀 Como Funciona

### 1. Criptografia (`ransomware.py`)
O script:
1. Gera uma chave com `Fernet.generate_key()` e salva em `chave.key`.
2. Percorre a pasta `test_files` procurando arquivos (exceto `ransomware.py` e arquivos `.key`).
3. Criptografa o conteúdo de cada arquivo.
4. Cria o arquivo `LEIA ISSO.txt` com uma mensagem de resgate fictícia.

**Execução:**
```bash
python ./ransomware.py
```
**Saída esperada:**
```text
Ransoware executado! Arquivos criptografados!
```

### 2. Descriptografia (`descriptografar.py`)
O script:
1. Carrega a chave salva em `chave.key`.
2. Percorre a pasta `test_files`.
3. Descriptografa cada arquivo usando a chave.
4. Restaura o conteúdo original.

**Execução:**
```bash
python ./descriptografar.py
```
**Saída esperada:**
```text
Arquivos restaurados com sucesso
```

## 🧠 Reflexão sobre Defesa e Prevenção

A simulação mostra como um ransomware age na prática, mas também evidencia medidas essenciais de proteção:

- Backups offline: A melhor defesa contra ransomware é ter cópias de segurança que não estejam acessíveis na rede.
- Antivírus e EDR atualizados: Detectam comportamentos anômalos, como criptografia em massa de arquivos.
- Sandboxing: Executar arquivos suspeitos em ambiente isolado antes de abrir na máquina real.
- Princípio do menor privilégio: Evitar rodar scripts e usuários com permissões de administrador sem necessidade.
- Conscientização do usuário: Desconfiar de anexos e links suspeitos (engenharia social).
- Autenticação em dois fatores (2FA) e gerenciadores de senhas: Reduzem o impacto de credenciais vazadas.

## 📸 Evidência de Execução

![Resultado no terminal](./images/resultado-terminal.jpeg)

*Execução dos scripts `ransomware.py` e `descriptografar.py` no terminal, mostrando a criptografia e a restauração dos arquivos.*

## 👩‍💻 Autora
Desenvolvido por Yasmin Nascimento como parte do desafio prático da DIO.
