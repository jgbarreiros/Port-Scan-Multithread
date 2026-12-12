# 🔍 Port Scanner em Python (Multithread)

Scanner de portas TCP em Python que usa `socket` e `threading` para identificar portas abertas em um IP ou domínio e mostrar o serviço mais comum associado a cada uma.

> **Por que isso importa para defesa:** saber quais portas estão expostas é o primeiro passo para reduzir a superfície de ataque, validar regras de firewall e confirmar o que um alerta de varredura no SIEM/IPS realmente viu.

## 🚀 Funcionalidades

- Varredura de um intervalo de portas definido pelo usuário
- Multithreading (uma thread por porta) para maior velocidade
- Identificação de mais de 70 serviços comuns (SSH, RDP, SMB, LDAP, bancos de dados, Elasticsearch, Kibana, Docker API, WinRM...)
- Aceita IP ou nome de domínio
- Timeout de 0,5 s por porta para evitar travamentos

## ▶️ Como usar

```bash
pip install pyfiglet
python portsacan.py
```

Exemplo de execução:

```text
Digite o domínio ou IP para escanear: 127.0.0.1
Porta inicial: 1
Porta final: 1024

Escaneando 127.0.0.1...

[+] Porta 22 ABERTA → SSH – Acesso remoto seguro
[+] Porta 80 ABERTA → HTTP – Serviço web

Scan finalizado.
```

## 🧠 Como funciona

1. O programa cria uma thread para cada porta do intervalo.
2. Cada thread tenta uma conexão TCP com `connect_ex`.
3. Se a conexão é aceita, a porta é marcada como aberta.
4. O serviço é identificado por um dicionário de portas conhecidas.

## 🛠️ Tecnologias

Python 3 · `socket` · `threading` · `pyfiglet`

## 🗺️ Próximos passos

- [ ] Argumentos de linha de comando (`argparse`) em vez de `input`
- [ ] Limite de threads simultâneas (`ThreadPoolExecutor`)
- [ ] Exportar resultado em JSON/CSV para importar em SIEM
- [ ] Banner grabbing para confirmar o serviço

## ⚠️ Aviso legal

Projeto para fins educacionais. Use apenas em redes e sistemas que você tem autorização para testar. Varredura sem permissão pode ser ilegal.

## 📄 Licença

MIT.

---

# 🔍 Python Port Scanner (Multithread)

A Python TCP port scanner using `socket` and `threading` that finds open ports on an IP address or domain and shows the most common service for each one.

**Features:** user-defined port range, one thread per port, 70+ known services, IP or domain input, 0.5 s timeout.

**Usage:** `pip install pyfiglet` then `python portsacan.py`.

**Legal notice:** for educational purposes only. Scan only networks and systems you are authorized to test.

**License:** MIT.
