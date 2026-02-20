# 📑 Cola rápida de Regex

| Símbolo | Significado | Exemplo | Resultado |
|---------|-------------|---------|-----------|
| `.`     | Qualquer caractere (exceto quebra de linha) | `/a.c/` | "abc", "axc" |
| `\d`    | Dígito (0–9) | `/\d\d/` | "12", "99" |
| `\w`    | Letra, número ou `_` | `/\w+/` | "abc123_" |
| `\s`    | Espaço em branco | `/\s/` | " " ou `\t` |
| `^`     | Início da string | `/^abc/` | "abc..." |
| `$`     | Fim da string | `/xyz$/` | "...xyz" |
| `*`     | Zero ou mais | `/a*/` | "", "a", "aaaa" |
| `+`     | Uma ou mais | `/a+/` | "a", "aaa" |
| `?`     | Zero ou uma | `/colou?r/` | "color", "colour" |
| `{n}`   | Exatamente n vezes | `/\d{4}/` | "2026" |
| `{n,}`  | Pelo menos n vezes | `/a{2,}/` | "aa", "aaa" |
| `{n,m}` | Entre n e m vezes | `/\d{2,4}/` | "12", "1234" |
| `[abc]` | Qualquer caractere dentro | `/[abc]/` | "a", "b", "c" |
| `[0-9]` | Intervalo | `/[0-9]/` | "0"–"9" |
| `[^abc]`| Negação (exceto) | `/[^abc]/` | "d", "x" |
| `(abc)` | Grupo | `/(ab)c/` | "abc" |
| `a|b`   | Alternância (ou) | `/cão|gato/` | "cão" ou "gato" |
| `g`     | Flag global | `/a/g` | todas as ocorrências |
| `i`     | Ignore case | `/abc/i` | "abc", "ABC" |
| `m`     | Multiline | `/^abc/m` | início de cada linha |

---

## 🎯 Dicas rápidas

- **Verificar se bate:**
```javascript
/^\d{4}-\d{2}-\d{2}$/.test("2026-02-20"); // true
