📚 LiterAlura — Catálogo de Livros

Projeto Java com interação via console, que consome a API pública do Gutendex para listar livros de domínio público. O objetivo é proporcionar uma experiência de busca literária rica, com recursos de filtragem, salvamento e exibição em diferentes formatos.

✨ Funcionalidades

    🔎 Buscar livros por título ou autor

    📃 Listar resultados no console com detalhes (idioma, autores, número de downloads)

    💾 Salvar livros em arquivo .json ou .txt

    🧠 Carregar catálogo salvo automaticamente

    ♻️ Interface textual interativa via console (Scanner)

    🌐 Consumo da API Gutendex (https://gutendex.com/)

    📁 Estrutura do Projeto
    catalogo-livros/
├── pom.xml                  # Configuração Maven com dependência Jackson
├── README.md
├── .gitignore
└── src/
    └── main/
        └── java/
            └── br/
                └── com/
                    └── catalogo/
                        ├── Main.java
                        ├── CatalogService.java
                        ├── FileService.java
                        ├── Livro.java
                        ├── Autor.java
                        └── GutendexResponse.java

🚀 Como Executar

    Certifique-se de ter o Java 17 e o Maven instalados.

    Baixe ou clone este repositório:
    git clone https://github.com/seu-usuario/catalogo-livros.git
cd catalogo-livros

Compile o projeto:
mvn compile

Execute o programa:
mvn exec:java -Dexec.mainClass=br.com.catalogo.Main

🖥️ Exemplo de Uso
=== Catálogo de Livros ===
1. Buscar livro por título
2. Listar livros buscados
3. Buscar por autor
4. Salvar catálogo em JSON
5. Salvar catálogo em TXT
6. Limpar catálogo
0. Sair

🛠️ Tecnologias Utilizadas

    Java 17

    Maven

    Jackson (Databind)

    API Gutendex (https://gutendex.com/)

📄 API Utilizada

Todos os dados de livros são obtidos da API pública:
📚 https://gutendex.com/books/?search=
💡 Melhorias Futuras

    Interface gráfica (GUI)

    Paginação dos resultados

    Filtros por idioma ou data

    Exportação em outros formatos (CSV)

🤝 Contribuindo

Contribuições são bem-vindas!
Você pode abrir uma issue ou um pull request.
📬 Contato

Projeto desenvolvido para fins educacionais.

Desenvolvido por [Kaize Araujo]
💼 GitHub: @Kaize-Araujo
