# 🔐 Bootcamp Santander Cibersegurança — Do Zero à Prática (DIO)

Repositório dedicado aos laboratórios práticos, evidências técnicas, análises de vulnerabilidades e medidas defensivas desenvolvidos durante o **Bootcamp Santander Cibersegurança** na **DIO (Digital Innovation One)**.

> **Aviso Ético e Legal:** Todos os testes e simulações documentados neste repositório foram executados exclusivamente em **ambientes locais e isolados** (máquinas virtuais, diretórios fictícios de teste e caixas SMTP sandbox), voltados estritamente para fins educacionais e defensivos.

---

## 📂 Desafios e Laboratórios Concluídos

| # | Laboratório | Ferramentas & Conceitos | Acesso |
| :---: | :--- | :--- | :---: |
| **01** | **Reconhecimento e Ataque de Força Bruta em FTP** | Kali Linux, Metasploitable 2, `Nmap`, `Medusa`, Wordlists, OWASP A05/A07 | [Acessar Lab 01](./01-brute-force-medusa-ftp/) |
| **02** | **Análise Prática e Defesa contra Ransomware e Keylogger** | Python, `cryptography (Fernet)`, `pynput`, `smtplib`, Mailtrap Sandbox, `.env` (CWE-798), IoCs & Blue Team | [Acessar Lab 02](./02-analise-defensiva-malware-python/) |

---

## 🗂️ Estrutura do Repositório

```text
santander-ciberseguranca-do-zero-a-pratica/
├── .gitignore
├── README.md
├── 01-brute-force-medusa-ftp/
│   ├── README.md
│   ├── users.txt
│   ├── pass.txt
│   └── images/
│       ├── kali-linux-nmap.jpeg
│       └── kali-linux-medusa.jpeg
└── 02-analise-defensiva-malware-python/
    ├── README.md
    └── .env.example
```

---

## 👤 Autor

**Airton Aparecido dos Santos Neto**  
- GitHub: [github.com/Airtons18](https://github.com/Airtons18)  
- LinkedIn: [linkedin.com/in/airton-santos-5815261b8](https://www.linkedin.com/in/airton-santos-5815261b8/)
