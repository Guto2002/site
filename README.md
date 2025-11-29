<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ELETRÔNICOS MEGA</title>
    <link rel="stylesheet" href="configura.css">
</head>
<body>
    <header>
        <h1>Eletrônicos Mega</h1>
    </header>

    <nav>
        <a href="cadpro.html" target="centro">Cadastro de produtos</a>
        <a href="lista.jsp" target="centro">Listagem de produtos</a>
        <a href="excpro.html" target="centro">Excluir produtos</a>
        <a href="altpro.html" target="centro">Alterar produtos</a>
        
    </nav>

    <main>
        <iframe src="apresentacao.html" name="centro"></iframe>
    </main>

    <footer>
        <p></p>
    </footer>
</body>
</html>


<!DOCTYPE html>
<html lang="pt-br">
    <head>
        <title>Alteraçao de Produtos</title>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
    </head>
    <body>
        <form method="get" action="carregaprod.jsp">
            <label for="cod"> Código do produto:</label>
            <input id="cod" type="number" name="codigo" required>
            <input type="submit" value="Buscar">
        </form>
    </body>
</html>



<%@page import="java.sql.Connection" %>
<%@page import="java.sql.PreparedStatement" %>
<%@page import="java.sql.DriverManager" %>
<%@page import="java.sql.ResultSet" %>
<%@page contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>

<!DOCTYPE html>
<html>
<head>
    <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
    <title>Alteração de Produtos</title>
</head>
<body>
<%
    try {
        Class.forName("com.mysql.cj.jdbc.Driver");
        Connection conecta = DriverManager.getConnection(
            "jdbc:mysql://localhost:3306/banco", "root", "Augusto22@"
        );

        // Verifica se o formulário foi enviado
        if (request.getMethod().equalsIgnoreCase("POST")) {

            // Recebe os dados do formulário
            int codigoAntigo = Integer.parseInt(request.getParameter("codigoAntigo"));
            int codigoNovo = Integer.parseInt(request.getParameter("codigo"));
            String nome = request.getParameter("nome");
            String marca = request.getParameter("marca");
            double preco = Double.parseDouble(request.getParameter("preco"));

            // Atualiza o produto
            PreparedStatement st = conecta.prepareStatement(
                "UPDATE produto SET codigo=?, nome=?, marca=?, preco=? WHERE codigo=?"
            );
            st.setInt(1, codigoNovo);
            st.setString(2, nome);
            st.setString(3, marca);
            st.setDouble(4, preco);
            st.setInt(5, codigoAntigo);

            int linhas = st.executeUpdate();

            if (linhas > 0) {
                out.print("<p style='color:green;'>✅ Produto alterado com sucesso!</p>");
            } else {
                out.print("<p style='color:red;'>❌ Nenhum produto foi alterado.</p>");
            }

            st.close();

        } else if (request.getParameter("codigo") != null) {
            // Caso o usuário esteja apenas buscando o produto
            int codigo = Integer.parseInt(request.getParameter("codigo"));

            PreparedStatement st = conecta.prepareStatement(
                "SELECT * FROM produto WHERE codigo = ?"
            );
            st.setInt(1, codigo);
            ResultSet rs = st.executeQuery();

            if (!rs.next()) {
                out.println("<p style='color:red;'>❌ Este produto não foi encontrado.</p>");
            } else {
%>
    <h2>Alterar Produto</h2>
    <form method="post" action="">
        <input type="hidden" name="codigoAntigo" value="<%= rs.getInt("codigo") %>">

        <p>
            <label for="codigo">Novo Código:</label>
            <input type="number" name="codigo" id="codigo" value="<%= rs.getInt("codigo") %>" required>
        </p>

        <p>
            <label for="nome">Nome do Produto:</label>
            <input type="text" name="nome" id="nome" size="70" value="<%= rs.getString("nome") %>" required>
        </p>

        <p>
            <label for="marca">Marca do Produto:</label>
            <input type="text" name="marca" id="marca" value="<%= rs.getString("marca") %>" required>
        </p>

        <p>
            <label for="preco">Preço do Produto:</label>
            <input type="number" step="0.01" name="preco" id="preco" value="<%= rs.getDouble("preco") %>" required>
        </p>

        <input type="submit" value="Salvar Alterações">
    </form>
<%
            }
            rs.close();
            st.close();
        } else {
            out.print("<p>Informe o código do produto na URL, por exemplo: <b>?codigo=1</b></p>");
        }

        conecta.close();
    } catch (Exception e) {
        out.print("<p style='color:red;'>Erro: " + e.getMessage() + "</p>");
    }
%>
</body>
</html>



<!DOCTYPE html>
<html>
    <head>
        <title>TODO supply a title</title>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
    </head>
    <body>
        <h1>Sobre nossa loja</h1>
        <p>
   Conecte-se ao futuro com os melhores eletrônicos do mercado!
        
   <image> <image
        </p>
    </body>
</html>


<!DOCTYPE html>
<html>
    <head>
        <title>TODO supply a title</title>
        <meta charset="ISO-8859-1">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
    </head>
    <body>
        <form method="post" action="salvar_produtos.jsp" method="post">

            <p>
                <label for="codigo">codigo:</label>
                <input type="text" name="codigo" id="codigo">
            </p>
            <p>
                <label for="nome">nome do produto:</label>
                <input type="text" name="nome" id="nome" size="50" maxlength="50">
            </p>
            <p> 
                <label for="marca">marca</label>
                <input type="text" name="marca" id="marca" maxlength="50">   
            <p>               
            </p>   
            <label for="preco">preço:</label>
            <input type="text" name="preco" id="preco">
            <p>

            </p>
            <p>
                <input type="submit" value="Salvar">
            </p>           
        </form>
    </body>
</html>


<%@page import="java.sql.Connection" %>
<%@page import="java.sql.PreparedStatement" %>
<%@page import="java.sql.DriverManager" %>
<%@page import="java.sql.ResultSet" %>
<%@page contentType="text/html; charset=UTF-8" pageEncoding="ISO-8859-1"%>

<!DOCTYPE html>
<html>
    <head>
        <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
        <title>Alteração de Produtos</title>
    </head>
    <body>
        <%
            // Recebe o código do produto a alterar
            int codigo;
            codigo = Integer.parseInt(request.getParameter("codigo"));

            // Conecta ao banco de dados
            Connection conecta;
            PreparedStatement st;
            Class.forName("com.mysql.cj.jdbc.Driver");
            conecta = DriverManager.getConnection("jdbc:mysql://localhost:3306/bancosite", "root", "Augusto22@");
            // Buscar o produto pelo código recebido
            st = conecta.prepareStatement("SELECT * FROM produto WHERE codigo = ? ");
            st.setInt(1, codigo);
            ResultSet resultado = st.executeQuery(); //Executa o comando
            if (!resultado.next()) {
                out.print("esse produto nao foi encontrado");
            } else { //se encontrou o produto
%>

        <form method="post"  action="altera_produtos.jsp">
            <p>
                <label for="codigo">codigo:</label>
                <input type="text" name="codigo" id="codigo" value="<%= resultado.getString("codigo")%>">
            </p>
            <p>
                <label for="nome">nome do produto:</label>
                <input type="text" name="nome" id="nome" size="50" value="<%= resultado.getString("nome")%>">
            </p>
            <p> 
                <label for="marca">marca</label>
                <input type="text" name="marca" id="marca" value="<%= resultado.getString("marca")%>">   
            <p>               
            </p>   
            <label for="preco">preço:</label>
            <input type="text" name="preco" id="preco" value="<%= resultado.getString("preco")%>">
            <p>

            </p>
            <p>
                <input type="submit" value="Salvar Alterações">
            </p>           
        </form>

        <%
            }
        %>
    </body>
</html>




* {
    margin: 0 auto
}
/* Reset básico */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

/* Cabeçalho */
header {
    width: 90%;
    background-color: #C0C0C0;
    padding: 10px;
    margin: 0 auto;
    text-align: center;
}

/* Menu de navegação */
nav {
    width: 90%;
    background-color: #210e6b;
    padding: 10px;
    display: flex;
    justify-content: space-around;
    align-items: center;
    margin: 0 auto;
}

nav a {
    color: white;
    text-decoration: none;
    font-weight: bold;
    transition: 0.3s;
}

nav a:hover {
    color: red;
}

/* Área principal */
main {
    width: 90%;
    height: 500px;
    padding: 10px;
    background-color: #ededed;
    margin: 0 auto;
    
}

/* Rodapé */
footer {
    width: 90%;
    padding: 10px;
    background-color: #494d05;
    color: white;
    text-align: center;
    margin: 0 auto;
}

/* Iframe */
iframe {
    border: 0;
    width: 100%;
    height: 500px;
}


!DOCTYPE html>
<html>
    <head>
        <title>Exclusão de Produtos</title>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
    </head>
    <body>
        <h1>Excluir Produtos</h1>
        <form method="get" action="excpro.jsp">
            <label for="cod">Código a excluir:</label>
            <input id="cod" type="number" name="codigo" required>
            <input type="submit" value="Excluir">
        </form>
    </body>
</html>


<%@page import="java.sql.Connection" %>
<%@page import="java.sql.DriverManager" %>
<%@page import="java.sql.PreparedStatement" %>
<%@page import="java.sql.SQLException" %>
<%@page contentType="text/html; charset=UTF-8" %>
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Excluir Produto</title>
</head>
<body>
    <h1>Excluir Produto</h1>

    <form method="post" action="excpro.jsp">
        <label>Código do Produto:</label>
        <input type="text" name="codigo" required>
        <input type="submit" value="Excluir">
    </form>

    <%
        // Pega o valor do campo do formulário
        String codigo = request.getParameter("codigo");

        // Só executa se o formulário foi enviado
        if (codigo != null) {
            Connection conecta = null;
            PreparedStatement stmt = null;

            try {
                // Conexão com o banco
                Class.forName("com.mysql.cj.jdbc.Driver");
                conecta = DriverManager.getConnection("jdbc:mysql://localhost:3306/bancosite", "root", "Augusto22@");

                // Comando SQL de exclusão
                String sql = "DELETE FROM produto WHERE codigo = ?";
                stmt = conecta.prepareStatement(sql);
                stmt.setString(1, codigo);

                int linhas = stmt.executeUpdate();

                if (linhas > 0) {
                    out.println("<p style='color:green'>Produto excluído com sucesso!</p>");
                } else {
                    out.println("<p style='color:red'>Nenhum produto encontrado com esse código.</p>");
                }

            } catch (ClassNotFoundException e) {
                out.println("<p style='color:red'>Erro: Driver JDBC não encontrado!</p>");
            } catch (SQLException e) {
                out.println("<p style='color:red'>Erro ao excluir produto: " + e.getMessage() + "</p>");
            } finally {
                if (stmt != null) stmt.close();
                if (conecta != null) conecta.close();
            }
        }
    %>

    <p><a href="listar_produtos.jsp">Voltar à listagem</a></p>
</body>
</html>


<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ELETRÔNICOS MEGA</title>
    <link rel="stylesheet" href="configura.css">
</head>
<body>
    <header>
        <h1>Eletrônicos Mega</h1>
    </header>

    <nav>
        <a href="cadpro.html" target="centro">Cadastro de produtos</a>
        <a href="lista.jsp" target="centro">Listagem de produtos</a>
        <a href="excpro.html" target="centro">Excluir produtos</a>
        <a href="altpro.html" target="centro">Alterar produtos</a>
        
    </nav>

    <main>
        <iframe src="apresentacao.html" name="centro"></iframe>
    </main>

    <footer>
        <p></p>
    </footer>
</body>
</html>


<%@page import="java.sql.Connection"%>
<%@page import="java.sql.PreparedStatement"%>
<%@page import="java.sql.DriverManager"%>
<%@page import="java.sql.ResultSet"%>
<%@page contentType="text/html" pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
    <head>
        <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
        <title>Listagem de produtos</title>
    </head>
    <body>
        <%
            try {
                Connection conecta;
                PreparedStatement st;
                Class.forName("com.mysql.cj.jdbc.Driver");
                conecta = DriverManager.getConnection("jdbc:mysql://127.0.0.1:3306/bancosite", "root", "Augusto22@");
                st = conecta.prepareStatement("SELECT * FROM produto");
                ResultSet rs = st.executeQuery();
        %>
        <table border="1">
            <tr>
                <th>Codigo</th><th>Nome</th><th>Marca</th><th>Preço</th>
            </tr>
            <%
                while (rs.next()){
            %>
            <tr>
                <td><%= rs.getString("codigo")%></td>
                <td><%= rs.getString("nome")%></td>
                <td><%= rs.getString("marca")%></td>
                <td><%= rs.getString("preco")%></td>
            </tr>       
            <%
            }
            %>
        </table>
        <%
            } catch (Exception x) {
            out.print("Mensagem de erro:" + x.getMessage());
            }
            %>
            </body>
</html>


<%@page import="java.sql.Connection"%>
<%@page import="java.sql.PreparedStatement"%>
<%@page contentType="text/html" pageEncoding="UTF-8"%>
<%@page import="java.sql.DriverManager"%>
<!DOCTYPE html>
<html>
    <head>
        <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
        <title>JSP Page</title>
    </head>
    <body>
        <%
          int codigo;
          String nome,marca;
          double preco;
          codigo = Integer.parseInt(request.getParameter("codigo"));
          nome = request.getParameter("nome");
          marca = request.getParameter("marca");
          preco = Double.parseDouble(request.getParameter("preco"));
          try {
          Connection conecta;
          PreparedStatement st;
          Class.forName("com.mysql.cj.jdbc.Driver");
          conecta = DriverManager.getConnection("jdbc:mysql://localhost:3306/bancosite", "root", "Augusto22@");
          st = conecta.prepareStatement("INSERT INTO produto VALUES(?,?,?,?)");
          st.setInt(1,codigo);
          st.setString(2, nome);
          st.setString(3, marca);
          st.setDouble(4, preco);
          st.executeUpdate(); //executa comando inset
          out.print("produto cadastrado com sucesso");
            } catch (Exception x) {
                  out.print("Mensagem de erro:" + x.getMessage());
            }
           
          %>
    </body>
</html>







