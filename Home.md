`<!DOCTYPE html>
<html lang="pt-br">
    <head>
        <meta charset="utf-8">
        <title>Login</title>
		<link rel="stylesheet" href="_css/cadastro.css"/>
		
    </head>
    <body>

       <header>
    	<div class="header">
          <a href="#default" class="logo">Logo Do Site</a>
           <div class="header-right">
                <a href="#contact">Contato</a>
                <a href="#about">Sobre</a>
           </div>
        </div>
        </header>
	    
	    <h5></h5>
        <form  method="post" action="#" id="formular">
		<h1>Login</h1><br>
		
		
		<fieldset id="grupo">
		
			<fieldset id="campo">
            <input type="text" name="email" placeholder="E-mail ou Usuário" style="width: 20em" id="cadas"><br>
			</fieldset>
			
			<fieldset id="camposenha">
            <input type="password" name="pass" placeholder="Senha" style="width: 20em" id="cadas"><br>
			</fieldset>
			
	        <div id="lembrar">
			<label >
                <input type="checkbox" name="lembrar-senha" value="1">Lembrar senha
            </label>
			</div>
			
			<div id="esquece">
			<a href="esqueceu-senha" target="_blank"id="esquece" style="color: black">Esqueceu a senha?</a>
			</div>

			<button type="submit" class="botao submit">Login</button><br>
			<br>
			<hr>
			
			<br>
			<button type="submit" class="botao submit" id="facebook">Logar com Facebook</button><br>
			<br>
			<button type="submit" class="botao submit" id="google">Logar com Google</button><br>
            <br>
			<h2>Ainda não criou sua conta? <a href="Esqueceu-senha" target="_blank" style="color: #2E2EFE" >Cadastre-se</a></h2>

		</fieldset>	
	
        </form>
        <br>

        <footer id="rodape">
<p>Copyright &copy; 2018 - By Yuri<br/> <a href="http://facebook.com/" target="_blank"> Facebook </a> | <a href="http://twiter.com/" target="_blank"> Twitter </a></p>
</footer>
</div>
    </body>
</html>`
