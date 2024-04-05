# MultipleLocalAuth

https://github.com/mapasculturais/plugin-MultipleLocalAuth

Para instalar o plugin, siga estes passos simples:

Navegue até a pasta `src/plugins`:

```bash
cd src/plugins
```

Em seguida, clone o repositório do plugin e nomeie-o como MultipleLocalAuth:

```bash
git clone https://github.com/mapasculturais/plugin-MultipleLocalAuth MultipleLocalAuth
```

Dentro da pasta do plugin, selecione a tag 3.0.0:

```bash
cd MultipleLocalAuth
git checkout v3.0.0^0
```

Para habilitar o plugin, abra o arquivo `dev/config.d/plugins.php` e adicione-o à lista de plugins.<br>
Basta incluir a linha abaixo dentro do array de plugins:

```bash
'MultipleLocalAuth' => ['namespace' => 'MultipleLocalAuth']
```

Por fim, modifique o arquivo `dev/config.d/auth.php`.<br>
Comente o provider Fake e descomente o provider do MultipleLocalAuth.
