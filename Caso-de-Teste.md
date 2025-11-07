<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Casos de Teste – FielScore</h1>
<p>Baseado na ISO-29119-3.</p>
<h2>⚠️ Legenda Prioridade</h2>
<ul>
<li>
<p>🔴 Alta</p>
</li>
<li>
<p>🟠 Média</p>
</li>
<li>
<p>🟢 Baixa</p>
</li>
</ul>
<hr>
<h1>1. AUTENTICAÇÃO (LOGIN)</h1>
<h2>CT01 – Realizar login com credenciais válidas 🔴</h2>
<p><strong>Rastreabilidade:</strong> RF-AUTH-01 – Autenticação com usuário válido.<br>
<strong>Pré-Condições:</strong> Usuário cadastrado; API ativa.</p>

Passo | Ação | Resultado Esperado
-- | -- | --
1 | Enviar POST /auth/login com email e senha válidos | 200 OK
2 | Validar corpo | Deve retornar token (string JWT)

</body></html><!--EndFragment-->
</body>
</html>