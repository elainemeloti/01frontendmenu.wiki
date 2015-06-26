### Arquivo HTML
<!--

<html>

<head>
<meta charset=utf-8"/>
<title>001 - Menu Responsivo</title>
<link href="001EstiloMenuResponsivo.css" rel="stylesheet">
</head>

<body>
	<nav class="menu">
		<a href="">HOME</a>
		<a href="">QUEM SOMOS</a>
		<a href="">EXPERIENTE</a>
		<a href="">PORTFÓLIO</a>
		<a href="">CONTATO</a>
	</nav>
</body>

</html>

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

-->