### `/similar música` ou `/similar artista`

Lista 10 resultados recomendados a partir de uma música ou artista passados como parâmetro.

A informação é obtida através do pedido [`recommendations`](https://developer.spotify.com/documentation/web-api/reference/browse/get-recommendations/), com `limit=10`.

O parâmetro é buscado na base de dados de músicas e de artistas através de dois pedidos [`search`](https://developer.spotify.com/documentation/web-api/reference/search/search/). Para decidir qual resultado será usado no pedido de recomendações, é feito um _fuzzy string matching_ através do método [`ratio` do pacote fuzzywuzzy](https://github.com/seatgeek/fuzzywuzzy#simple-ratio) entre o primeiro retorno de cada pedido e o parâmetro. Aquele que retornar um melhor `ratio` será utilizado. O parâmetro é considerado artista caso ele seja igual para os dois resultados.

Respostas são impressas no formato: _Nome da Música_ - Nome dos Artistas
