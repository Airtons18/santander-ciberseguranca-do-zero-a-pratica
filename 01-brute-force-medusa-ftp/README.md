# 🔐 Lab 01 — Reconhecimento (Nmap) e Ataque de Força Bruta em FTP (Medusa)

Laboratório prático desenvolvido no **Bootcamp Santander Cibersegurança (DIO)** demonstrando a fase de reconhecimento de serviços/SO e a execução controlada de um ataque de força bruta (dicionário) contra o serviço **FTP (porta 21)** utilizando **Kali Linux**, **Nmap**, **Medusa** e **Metasploitable 2**.

> **Aviso Ético e Legal:** Todos os procedimentos abaixo foram realizados exclusivamente em **ambiente local isolado de laboratório** (máquinas virtuais próprias), com finalidade estritamente educacional e defensiva.

---

## 🎯 Objetivos do Laboratório

- Realizar o reconhecimento inicial para identificar portas abertas, versões de serviços e sistema operacional do alvo com **Nmap**.
- Compreender o funcionamento de ataques de força bruta contra serviços de rede (**FTP**).
- Utilizar **Kali Linux** e **Medusa** com *wordlists* customizadas (`users.txt` e `pass.txt`) para auditar credenciais fracas em ambiente controlado.
- Documentar evidências técnicas reais e propor medidas práticas de mitigação (*Blue Team / AppSec*).

---

## 🛠️ Ambiente de Laboratório

| Componente | Especificação |
| :--- | :--- |
| **Hypervisor** | Oracle VM VirtualBox (Rede NAT compartilhada / ambiente isolado) |
| **Máquina Atacante** | Kali Linux (`Nmap 7.993`, `Medusa v2.3`) |
| **Máquina Alvo** | Metasploitable 2 (`192.168.50.4`) |
| **Serviço Alvo** | FTP (`21/tcp — vsftpd 2.3.4`) |

---

## 🔎 1. Reconhecimento e Sondagem do Alvo

Antes de qualquer tentativa de autenticação, foi validada a conectividade com o alvo e executada uma varredura de serviços, versões e detecção de sistema operacional.

### Teste de Conectividade (ICMP)
```bash
ping -c 4 192.168.50.4
```

### Varredura de Portas, Serviços e Sistema Operacional (Nmap)
```bash
nmap -sV -O 192.168.50.4
```

**Parâmetros utilizados:**
- `-sV`: identifica os serviços ativos e suas respectivas versões (*Service/Version Detection*).
- `-O`: executa *OS Fingerprinting* para identificar o sistema operacional do alvo (`Unix / Linux`).

**Principais achados da varredura (`23` portas TCP abertas):**
- **`21/tcp` (`ftp`)** — `vsftpd 2.3.4` *(alvo principal deste laboratório; versão legada também conhecida historicamente pela CVE-2011-2523)*
- **`22/tcp` (`ssh`)** — `OpenSSH 4.7p1 Debian 8ubuntu1`
- **`23/tcp` (`telnet`)** — `Linux telnetd` *(protocolo legado sem criptografia)*
- **`80/tcp` (`http`)** — `Apache httpd 2.2.8`
- **`139/tcp` e `445/tcp` (`netbios-ssn`)** — `Samba smbd 3.X - 4.X`
- **`2121/tcp` (`ftp`)** — `ProFTPD 1.3.1`
- **`3306/tcp` (`mysql`)**, **`5432/tcp` (`postgresql`)**, **`5900/tcp` (`vnc`)**, **`8180/tcp` (`Apache Tomcat`)**

### 📸 Evidência — Execução e Saída do Nmap
![Varredura Nmap no Metasploitable 2](./images/kali-linux-nmap.jpeg)

---

## 📂 2. Preparação das Wordlists

Com o serviço FTP confirmado na porta `21/tcp`, foram criadas duas *wordlists* customizadas com usuários e senhas padrão/fracas comuns em sistemas mal configurados:

- **[`users.txt`](./users.txt):**
```text
user
msfadmin
admin
root
service
```

- **[`pass.txt`](./pass.txt):**
```text
user
password
qwerty
msfadmin
service
```

---

## 🚀 3. Execução do Ataque de Força Bruta em FTP (Medusa)

Com as listas preparadas, o Medusa foi executado contra a porta `21/tcp` do Metasploitable 2:

```bash
medusa -h 192.168.50.4 -U users.txt -P pass.txt -M ftp -t 2 -T 50
```

**Parâmetros utilizados:**
- `-h 192.168.50.4`: IP do servidor alvo.
- `-U users.txt`: *wordlist* de nomes de usuários.
- `-P pass.txt`: *wordlist* de senhas.
- `-M ftp`: módulo do protocolo alvo (`FTP`).
- `-t 2`: número de conexões paralelas por host.
- `-T 50`: limite total de *threads* simultâneas.

---

## ✅ 4. Evidências e Resultados Obtidos

Em pouco mais de 1 minuto, o Medusa validou **3 pares de credenciais ativas e vulneráveis** (`[SUCCESS]`) no serviço FTP:

| Usuário | Senha | Serviço | Risco Identificado |
| :--- | :--- | :--- | :--- |
| `user` | `user` | FTP (`21/tcp`) | Senha idêntica ao nome de usuário |
| `msfadmin` | `msfadmin` | FTP (`21/tcp`) | Credencial padrão administrativa mantida ativa |
| `service` | `service` | FTP (`21/tcp`) | Conta de serviço com senha fraca/previsível |

### 📸 Evidência — Execução e Saída do Medusa
![Ataque de Força Bruta no FTP com Medusa](./images/kali-linux-medusa.jpeg)

---

## 🛡️ 5. Medidas de Mitigação e Defesa (Blue Team / AppSec)

As falhas exploradas neste laboratório refletem riscos clássicos do **OWASP A07 (Identification and Authentication Failures)** e **OWASP A05 (Security Misconfiguration)**. Em ambientes reais de produção, recomenda-se:

1. **Substituir FTP por SFTP ou FTPS:** o FTP tradicional trafega credenciais e arquivos em texto claro. Desative a porta `21/tcp` e utilize **SFTP** (sobre SSH) com autenticação por chaves criptográficas.
2. **Eliminar Credenciais Padrão e Aplicar Política de Senhas Fortes:** remover ou desabilitar contas padrão de fábrica (`msfadmin`, `user`, `service`) e exigir senhas longas, complexas e únicas, armazenadas com *hashing* seguro (*PBKDF2 / Argon2* com *Salt*).
3. **Implementar *Account Lockout* e *Rate Limiting*:** bloquear automaticamente IPs ou contas após tentativas consecutivas falhas de login utilizando ferramentas como **Fail2Ban** ou mecanismos de bloqueio persistente na camada de aplicação.
4. **Redução da Superfície de Ataque (Hardening):** desativar serviços legados e desnecessários expostos no reconhecimento (`telnet`, `bindshell`, versões desatualizadas como `vsftpd 2.3.4`) e restringir acessos via Firewall/VPN.
5. **Monitoramento e Detecção (OWASP A09 — Security Logging):** centralizar logs de autenticação em um SIEM para gerar alertas em tempo real diante de picos de falhas vindas de um mesmo IP.

---

## 📚 Referências

- [Nmap Reference Guide](https://nmap.org/book/)
- [Medusa Documentation](http://www.foofus.net/jmk/medusa/medusa.html)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

---

## 👤 Autor

**Airton Aparecido dos Santos Neto**  
- GitHub: [github.com/Airtons18](https://github.com/Airtons18)  
- LinkedIn: [linkedin.com/in/airton-santos-5815261b8](https://www.linkedin.com/in/airton-santos-5815261b8/)
