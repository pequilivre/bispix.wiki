# Classe ``Principal``

A classe ``Principal`` é responsável por manipular dados referentes à página principal.

# Métodos
- ``parametros($nomeMetodo, $query)``:<br> 
Redireciona a chamada para o método ``$nomeMetodo``. Em alguns casos, uma consulta ``$query`` é passada para ``$nomeMetodo``.

- ``parametrosResultados($query)``:<br>
Retorna os parâmetros a serem passados para página resultados. Os resultados serão apresentados de acordo com a consulta ``$query``.
