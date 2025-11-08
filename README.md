# Criando-seu-Primeiro-Site-Completo-com-HTML
Este desafio tem como objetivo, criar um site "quase" completo, com tudo o que vi neste módulo. Os temas que deverão ser abordados são: Formulários, Estruturação e formatação de texto, Mídias, Tabelas.

- Formulários
- Estruturação e formatação de texto
- Mídias
- Tabelas

1. Foi criado um site de uma clínica médica (cínica Veterinária)
2. Este site deve conter o seguinte menu de navegação:
    - Página Principal
    - Sobre a clínica
    - Horário de Atendimento
    - Contato

 ### Estrutura de Pastas

```html 
/
├── index.html (ou Home.html) 
├── Sobre.html
├── Atendimento.html
├── Contato.html
├── css/
│   ├── patrao.css ← fica o css do Menu e Reader
│   ├── home.css
│   ├── sobre.css
│   ├── atendimento.css
│   └── contato.css
└── img/
    ├── logo2.png
    ├── header-home.jpg
    ├── header-sobre.jpg
    ├── header-atendimento.jpg
    └── header-contato.jpg

```

Dica extra para criar está extrutura:
Usar o teclado (Windows)

1. Ative o teclado numérico (pressione Num Lock se necessário).

2. Segure Alt e digite o código numérico no teclado numérico:

    - `Alt` + `195` → ├

    - `Alt` + `196` → ─

    - `Alt` + `192` → └

    - `Alt` + `179` → │

👉 Então, para montar ├──, você digita:

Alt + 195, depois Alt + 196 duas vezes.

### Estrutura das página padrão (index.html)
O menu e o footer tem a mesma estrutura para todas as páginas como foi pedido.

### Menu
Contém a logo da clínica e os links de navegação:



```html
    <ul>
        <li><a href="index.html">Home</a></li>
        <li><a href="Sobre.html">Sobre</a></li>
        <li><a href="Atendimento.html">Atendimento</a></li>
        <li><a href="Contato.html">Contato</a></li>
    </ul>
```

Todas as páginas forão estilizadas com css que foi organizados tentro da pasta `css` dentro de padrao.css fica os estilos do `Menu` e `Reader` porque em todas as paginas tem o mesmo `Menu` e `Reader`


### Página Principal
1. tem uma imagem no **Header**.
2. Em **Content** uma breve descrição sobre a clínica e um vídeo do **youtube**.
3. **Menu** e **Footer** padrões em todas as páginas.

### Sobre a clínica
1. Tem uma imagem diferente no **Header**.
2. Em **Content** um texto falando sobre a clínica.
3. **Menu** e **Footer** padrões em todas as páginas.

### Horário de Atendimento
1. Tem uma imagem diferente no **Header**.
2. Em **Content** um pequeno texto falando sobre os serviços, e uma tabela de preços, onde cada linha é um serviço, com o preço de cada um de acordo com os dias da semana.

|Serviços |Segunda a Sexta | Sábados | Feriados |
|---|---|---|---|
|Consulta Veterinária | 08h - 19h  | 08h - 14h | 08h - 14h  |
|Banho e Tosa Completa | 08h - 19h  | 08h - 14h | 08h - 14h  |
|Exames Laboratoriais | 08h - 19h  | 08h - 14h |  -   |
|Vacinação | 08h - 19h  | 08h - 18h | 08h - 14h |
|Exames Laboratoriais | 08h - 19h  | 08h - 18h | 08h - 14h |
|Atendimento Emergencial | 08h - 19h  | 08h - 18h | 08h - 14h |
|||||

3. **Menu** e **Footer** padrões em todas as páginas.

### Contato
1. Tem uma imagem diferente no **Header**.
2. Em **Content** deve ter:
    - Os telefones de contato (celular e whatsapp)
    - Endereço completo da clínica
    - Um Iframe com o Google Maps apontando o endereço da clínica
    - Um formulário de contato com:
        - Nome (type="text")
        - E-mail (type="email")
        - Assunto (type="text")
        - Mensagem (textarea)
        - Botões de envias e limpar formulário

3. **Menu** e **Footer** padrões em todas as páginas.


