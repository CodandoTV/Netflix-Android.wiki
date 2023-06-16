## TMDB Recomendações

Caso queira rodar o projeto com suas credenciais de autenticação da API The Movie DB recomendamos que siga os seguintes passos:

### Criar um Token para acesso de leitura à API - The Movie DB 
1.  Caso não possua, crie uma conta no [The Movie DB](https://www.themoviedb.org/signup)
2.  Para criar o token:
    2.1 Acesse: https://www.themoviedb.org/settings/api
    2.2 Clique na aba **Create**; 
    2.3 Em seguida, selecione **Developer**; 

    ![Create Token API](/files/tmdb-api-create.png "Create Token API")
    

    2.4 Aceite os termos de uso;
    2.5 Preencha os campos de acordo com suas informações;
    2.6 SUGESTÕES:
    >2.6.1  **Type of Use**: Mobile Application; 
    >2.6.2  **Application Name**: StreamPlayerApp; 
    >2.6.3  **Application URL**: https://github.com/CodandoTV/StreamPlayerApp; 
    >2.6.4  **Application Summary**: O projeto StreamPlayerApp é um clone do Netflix, desenvolvido de forma colaborativa e gratuita para a comunidade; 
    >2.6.6  Os demais campos podem ser preenchidos de acordo com suas informações.

    2.7 Em seguida clique em **Submit**; 
3.  Ao final do processo acesse a aba **Overview** e o token estará no campo **API Read Access Token**. 

![API Read Access Token](/files/tmdb-api-end.png "API Read Access Token")

 
 
### Criar variável de ambiente para armazenar o Token