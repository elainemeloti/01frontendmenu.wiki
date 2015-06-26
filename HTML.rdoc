(({}))Arquivo CSS

* {
	margin: 0;
	padding: 0;
	text-decoration: none;
 }
  
body {
	font: Arial 10px;
	
}

.menu {
	max-width: 800px;
	margin: auto;
	border-radius: 50px;
	background: #F38630;
	text-align: center;
}

.menu  > a { /*aumentar a espessura do retângulo*/
	display: inline-block;
	padding: 15px;
	color: #E0E4CC;
}

/* Medidas da tela: http://www.princiweb.com.br/blog/front-end/css/breakpoints-e-logica-em-media-queries.html*/
@media (max-width: 800px) /*Sua resolução é de 800px? Se sim, aceite essas configurações*/ {
	.menu > a {
		display: block;
		border-bottom: 1px solid #FFF;
	}
}
(({}))