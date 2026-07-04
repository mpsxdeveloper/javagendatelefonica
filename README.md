# javagendatelefonica

Sistema web em Java para registro de contatos, desenvolvido como projeto de estudo utilizando JSP, JSTL, Servlets, MySQL e Materialize.

---

## Upload de imagens

As imagens são enviadas via formulário e processadas pelo Servlet.

Elas são salvas em um diretório chamado **"fotos"**, dentro do diretório de deploy da aplicação no servidor.

### Limitação técnica

Como o armazenamento utiliza o caminho obtido por:

```
request.getServletContext().getRealPath("")
```

as imagens são salvas dentro do diretório de execução da aplicação.

Isso faz com que, a cada redeploy da aplicação, o diretório seja recriado, resultando na perda das imagens, enquanto apenas o nome permanece registrado no banco de dados.

---

## 📝 Nota sobre o projeto

Este é um projeto legado, preservado em seu formato original para fins de portfólio e como registro da evolução técnica.

Trata-se de uma aplicação desenvolvida para estudo, não devendo ser utilizada em ambientes de produção.
