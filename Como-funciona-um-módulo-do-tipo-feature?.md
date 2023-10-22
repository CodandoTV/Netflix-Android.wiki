# Raio-X de um módulo Feature

O diagrama a seguir mostra uma radiografia ⚠️ de um módulo do tipo feature:

![RaioX de um feature module](https://github.com/CodandoTV/StreamPlayerApp/assets/9204234/6a937d77-70f1-423c-bc05-6973f1f899c2)

Claro que, nem sempre um módulo feature precisa ter todos esses elementos, mas em boa parte dos casos, temos os seguintes pacotes:

- **Data** 📚: aonde é definido a fonte dos dados, os quais podem ser disponibilizados para o módulo como um [Repository](https://jamboard.google.com/d/1xYkPDpskY4yOI9VfxNsu4VED-31-PKqg8jk2R2uxLEQ/edit?usp=share_link);

- **Domain 📐**: aonde temos classes que representam estado da nossa regra de negócio (models) e os `UseCases` que permitem acessar a camada de dados de uma forma mais abstrata;

- **DI 🏭**: aonde temos a construção dos objetos, esse pacote não está no diagrama, mas nele definimos como o Koin deve criar as instâncias necessárias para o módulo funcionar;

- **Presentation 🎨**: aonde colocamos nossos componentes de UI, nossas telas e os `ViewModels` que se relacionam fortemente com os `UseCases` da camada de Domain.

O que mais importa aqui não é o nome dos pacotes, mas sim o **protocolo de comunicação** entre os diferentes **elementos** de software.