Here is the code to create a sticky footer to your website:

### HTML

    <body>
      <div class="wrapper">
        <%= yield %>
        <div id="push"></div>
      </div>
      <footer class="site-footer"></footer>
    </body>


### CSS

    body, html {
      height: 100%;
    }

    .wrapper {
      border: 1px solid blue;
      height: 100%;
      height: auto !important;
      margin: 0 auto -40px;
      min-height: 100%;
      padding: 0 15px;
      position: relative;
    }

    #push {
      height: 40px;
    }

    .site-footer {
      background-color: #F5F5F5;
      height: 40px;
      padding: 15px;
      position: relative;
      width: 100%;
    }