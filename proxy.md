
````markdown
# Configuração de Proxy no Git Bash

## Passos

### 1. Abrir o Git Bash
Abra o terminal **Git Bash** no Windows.

### 2. Configurar o proxy HTTP e HTTPS

```bash
git config --global http.proxy http://pm-est.alineneves:Ans250891.@10.15.54.40:8080
git config --global https.proxy http://pm-est.alineneves:Ans250891.@10.15.54.40:8080
````

### 3. Verificar se a configuração foi aplicada

```bash
git config --global --get http.proxy
git config --global --get https.proxy
```

**Saída esperada:**

```
http://pm-est.alineneves:Ans250891.@10.15.54.40:8080
http://pm-est.alineneves:Ans250891.@10.15.54.40:8080
```

### 4. Testar a conexão com o GitHub

```bash
git ls-remote https://github.com
```

Se aparecer uma lista de hashes, o proxy está funcionando corretamente.

### 5. Remover o proxy (se precisar reconfigurar)

```bash
git config --global --unset http.proxy
git config --global --unset https.proxy
```

````

---

✅ **Dica:**  
No Markdown, tudo o que está dentro de três crases (```) e marcado como `bash` será formatado com destaque de código de terminal.  

Quer que eu gere esse arquivo `.md` pronto para baixar (ex: `configurar-proxy-git.md`)?
````
