# Simulação de Malwares em Python — Ransomware e Keylogger (Projeto Educacional)

> ⚠️ **Aviso:** Este repositório tem fins **exclusivamente educacionais**, desenvolvido como parte do curso de Cibersegurança da [DIO](https://www.dio.me/). Os scripts foram executados em **ambiente controlado e isolado** (máquina virtual sem acesso à internet ou dados reais), sem nenhuma aplicação contra terceiros. Nenhum dado real foi coletado, sequestrado ou exfiltrado.

## 📌 Sobre o projeto

Este projeto documenta a implementação e/ou o estudo de dois exemplos clássicos de malware — **Ransomware** e **Keylogger** — simulados em Python, com o objetivo de:

- Compreender, na prática, como essas ameaças funcionam por dentro;
- Identificar quais vulnerabilidades técnicas e falhas humanas elas exploram;
- Refletir sobre estratégias reais de defesa e prevenção.

## 🎯 Objetivos de aprendizagem

- [ ] Compreender o funcionamento prático de Ransomware e Keylogger
- [ ] Identificar como esses malwares exploram vulnerabilidades e brechas humanas
- [ ] Programar scripts simples em Python simulando ataques reais em ambiente controlado
- [ ] Refletir sobre estratégias de defesa e prevenção
- [ ] Documentar o processo e utilizar o GitHub como portfólio técnico

## 🧪 Ambiente utilizado

| Item | Descrição |
|---|---|
| Sistema operacional | _(ex: Windows 11 em VM / Ubuntu em VM / etc.)_ |
| Python | 3.14.7 |
| Isolamento | Máquina virtual sem rede externa / pasta de testes isolada |
| Bibliotecas | `cryptography` (Fernet), `pynput`, `smtplib`, `os` |

## 🔐 Parte 1 — Ransomware Simulado

### O que foi feito
Scripts fornecidos pelo curso (`ransoware.py` e `descriptografar.py`) que:
1. Percorrem a pasta `test_files/` em busca de arquivos;
2. Criptografam esses arquivos usando criptografia simétrica (**Fernet**, da biblioteca `cryptography`), salvando a chave gerada em `chave.key`;
3. Geram um arquivo `LEIA ISSO.txt` simulando uma mensagem de "pedido de resgate";
4. Descriptografam os arquivos de volta ao estado original, usando a chave salva em `chave.key`.

### Como funciona (conceito)
- A criptografia simétrica usa **uma única chave** tanto para cifrar quanto para decifrar os dados.
- O Fernet garante que os dados criptografados não possam ser lidos ou alterados sem a chave correta.
- Em um ransomware real, essa chave seria mantida pelo atacante e só devolvida (ou não) mediante pagamento — por isso a importância de backups offline.

### Passo a passo da execução
1. Verificar o conteúdo original dos arquivos em `test_files/` (ex: `senhas.txt`);
2. Rodar `python3 ransoware.py` — isso gera a `chave.key`, criptografa os arquivos de `test_files/` e cria o `LEIA ISSO.txt` com a mensagem de resgate;
3. Verificar que o conteúdo de `test_files/senhas.txt` ficou ilegível;
4. Rodar `python3 descriptografar.py`, que usa a `chave.key` para reverter a criptografia;
5. Confirmar que o conteúdo de `test_files/senhas.txt` voltou ao original.

### 📸 Onde tirar print
- Conteúdo de `test_files/senhas.txt` **antes** da criptografia (`cat test_files/senhas.txt`);
- Terminal rodando `python3 ransoware.py` com a mensagem "Ransoware executado! Arquivos criptografos!";
- Conteúdo **criptografado** de `test_files/senhas.txt` (ilegível);
- Conteúdo do `LEIA ISSO.txt` gerado (mensagem de "resgate");
- Terminal rodando `python3 descriptografar.py` com a mensagem "Arquivos restaurados com sucesso";
- Conteúdo **restaurado** de `test_files/senhas.txt`, igual ao original.

## ⌨️ Parte 2 — Keylogger Simulado

### Scripts utilizados
- `keylogger.pyw` — captura as teclas digitadas e salva localmente em `log.txt`;
- `keylogger_email.py` — faz a mesma captura, mas em vez de salvar em arquivo, acumula o texto e **envia por e-mail a cada 60 segundos** via SMTP (`smtplib`).

### Como funciona (conceito)
- Um keylogger intercepta os eventos de teclado do sistema operacional antes (ou junto) deles chegarem ao aplicativo em uso;
- Em um ataque real, isso é usado para capturar senhas, mensagens e dados sensíveis sem o conhecimento da vítima;
- O envio por e-mail (SMTP) simula como o atacante recuperaria remotamente os dados capturados, sem precisar de acesso físico à máquina.

### ⚠️ Nota sobre ambiente de rede isolado
Como o teste foi feito em uma VM com acesso à internet restrito por segurança (para evitar qualquer risco com o ransomware simulado), o envio real via Gmail (porta 587) não foi possível de forma estável. Para comprovar o funcionamento do `keylogger_email.py` sem depender de uma conta de e-mail real, foi utilizado um **servidor SMTP local de teste** (`aiosmtpd`), rodando em `localhost:1025`. Essa é uma prática comum em testes de software e permitiu confirmar, no próprio terminal do servidor local, que o e-mail com os dados capturados era montado e enviado corretamente pelo script.

### Passo a passo da execução

**1. Keylogger local (`keylogger.pyw`)**
```bash
python3 keylogger.pyw
# digitar texto de teste em outro lugar
# Ctrl+C para encerrar
cat log.txt
```

**2. Keylogger com envio por e-mail (`keylogger_email.py`), usando servidor SMTP local**

Terminal A (sobe o servidor de teste e fica escutando):
```bash
source venv/bin/activate
python3 -m aiosmtpd -n -l localhost:1025
```

Terminal B (roda o keylogger, com a linha de conexão do script temporariamente ajustada para `smtplib.SMTP("localhost", 1025)` em vez do Gmail):
```bash
source venv/bin/activate
python3 keylogger_email.py
# digitar texto de teste
# aguardar ~60s
```

O conteúdo capturado aparece impresso no Terminal A, comprovando o envio.

### 📸 Onde tirar print
- Terminal rodando `keylogger.pyw` e o conteúdo gerado em `log.txt`;
- Terminal A (`aiosmtpd`) mostrando que está escutando (`LISTEN` na porta 1025);
- Terminal B rodando `keylogger_email.py` com o texto de teste sendo digitado;
- Terminal A mostrando o conteúdo do e-mail "recebido" com os dados capturados.

### 🔒 Alerta de segurança encontrado
O script `keylogger_email.py`, como veio do material do curso, continha uma **senha de aplicativo do Gmail diretamente no código-fonte** (hardcoded). Essa credencial foi removida do script antes de subir ao repositório público (substituída por um placeholder, ex: `SENHA_EMAIL = "SUA_SENHA_AQUI"`), já que ela não é necessária para o funcionamento do exemplo documentado (que usou um servidor SMTP local de teste). Esse é, por si só, um ótimo exemplo real de má prática de segurança — credenciais nunca devem ser deixadas diretamente no código, especialmente em repositórios públicos.

## 🛡️ Reflexão sobre Defesa e Prevenção

| Ameaça | Como se proteger |
|---|---|
| Ransomware | Backups regulares e offline/offsite, antivírus/EDR atualizado, não abrir anexos/links suspeitos, segmentação de rede |
| Keylogger | Antivírus com proteção em tempo real, autenticação multifator (reduz o impacto de senha capturada), teclados virtuais em sites sensíveis, cuidado com downloads de fontes não confiáveis |
| Geral | Firewall ativo, sandboxing de arquivos suspeitos, atualização constante do sistema, conscientização e treinamento do usuário final (o elo mais explorado em ataques reais) |

### Principais aprendizados

Fazendo esse projeto, tanto assistindo às aulas quanto executando os scripts na prática, o principal aprendizado foi a importância de tomar cuidado com tudo que se clica e se baixa. Malwares como o keylogger geralmente chegam até a vítima por **phishing** (e-mails ou links maliciosos disfarçados de algo legítimo), então desconfiar de e-mails que parecem ser do banco ou de outras instituições é essencial — nesses casos, o ideal é sempre verificar diretamente com a instituição pelo aplicativo oficial ou por telefone, nunca clicando em links recebidos por e-mail.

Montar o keylogger foi uma parte bem interessante do projeto: antes de fazer, eu não imaginava que seria algo tão acessível de implementar. Ao mesmo tempo, percebi que o que construímos aqui é uma versão bem simples — existem técnicas muito mais avançadas para tornar um keylogger praticamente imperceptível para a vítima e para softwares de segurança.

Na parte prática também tive dificuldades para enviar os dados capturados por e-mail (por restrições de rede do ambiente isolado da VM), mas consegui contornar isso montando um servidor SMTP local dentro do próprio Kali Linux para simular o recebimento do e-mail — o que, inclusive, acabou sendo um aprendizado extra sobre como testar esse tipo de funcionalidade sem depender de serviços externos.

## 📁 Estrutura do repositório

```
├── README.md
├── ransomware/
│   ├── ransoware.py
│   ├── descriptografar.py
│   └── test_files/
├── keylogger/
│   └── keylogger_email.py
└── images/
    ├── ransomware_antes.png
    ├── ransomware_criptografado.png
    ├── ransomware_resgate.png
    ├── ransomware_restaurado.png
    ├── keylogger_execucao.png
    └── keylogger_arquivo_gerado.png
```

> Observação: `chave.key` e `LEIA ISSO.txt` são **gerados automaticamente** ao rodar o `ransoware.py` — não precisam ser criados manualmente nem versionados no Git (considere colocá-los no `.gitignore` se quiser manter o repositório mais limpo, já que são artefatos da execução, não código).

## 🚀 Como executar

```bash
# Instalar dependências (dentro do ambiente virtual)
pip install cryptography pynput

# Rodar o ransomware simulado
python3 ransoware.py
python3 descriptografar.py

# Rodar o keylogger simulado
python3 keylogger_email.py
```

## 📚 Referências

- [Documentação oficial do Python](https://docs.python.org/3/)
- [Cryptography (Fernet)](https://cryptography.io/)
- [pynput](https://pypi.org/project/pynput/)
- [smtplib](https://docs.python.org/3/library/smtplib.html)

## ✍️ Autor

**André** — Projeto desenvolvido durante o curso de Cibersegurança da [DIO](https://www.dio.me/).
