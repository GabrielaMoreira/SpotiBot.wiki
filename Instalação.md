### Dependências

Sugere-se o uso do [pipenv](https://docs.pipenv.org/) para instalar os pacotes necessários. Basta rodar:

`$ pipenv install`

Assim, serão instalados os pacotes:

* `telepot`: Pacote para conectar com a [API de Bots do Telegram](https://core.telegram.org/bots/api)
* `spotipy`: Pacote para conectar com a [API do Spotify](https://developer.spotify.com/documentation/web-api/)
* `fuzzywuzzy`: Pacote para _fuzzy string matching_
* `simplejson`: Pacote para arquivos JSON
* `python-dotenv`: Pacote para carregar arquivos `.env` com os credenciais.

### Credenciais

Lembre-se de alterar o arquivo [credenciais.env](https://github.com/GabrielaMoreira/SpotiBot/blob/master/credenciais.env) para conter seus credenciais.
* `SPOTIPY_CLIENT_ID`, `SPOTIPY_CLIENT_SECRET` e `SPOTIPY_REDIRECT_URI` podem ser obtidos depois de registrar sua aplicação no [Spotify Developer](https://developer.spotify.com/dashboard/). O campo `SPOTIPY_REDIRECT_URI` é usado apenas para verificação na fase de autenticação, então é necessário apenas que seu conteúdo seja alguma URI autorizada na Dashboard.
* `TELEGRAM_BOT_TOKEN` pode ser obtido com uma conversa com o pai dos bots do Telegram, o [@BotFather](http://t.me/BotFather).

### Rodando

Para deixar o bot rodando sem interrupções, você pode querer usar o [nohup](https://linux.die.net/man/1/nohup):

`nohup python spotibot.py &`
