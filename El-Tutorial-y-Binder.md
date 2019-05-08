Este tutorial esta diseñado para tomarse a través de [MyBinder.org/](https://mybinder.org/).

>El Proyecto Binder es una comunidad abierta que hace posible crear entornos compartibles, interactivos y reproducibles. El principal producto técnico que crea la comunidad se llama BinderHub, y existe una implementación de BinderHub en mybinder.org. Este sitio web es administrado por el Proyecto Binder como un servicio público para facilitar que otros compartan su trabajo.

Lo que hace MyBinder es crear un contenedor `Docker` (:rotating_light: ***alerta nerd*** :rotating_light:) basada en un repositorio de código (no sólo de GitHub :1st_place_medal:). Este contenedor va a tener todos los archivos que incluyas en tu repositorio y activar una instancia de `BinderHub` en servidor en algún lugar de un gran país donde olvidaron construir un lugar donde no queme el sol... ¿en que iba? Ah si, esta instancia tiene tu código y archivos. Por defecto va a activar un servidor de Jupyter Notebooks. Puedes configurar esto para que sea una instancia de Jupyter Lab, Rstudio, Shiny, Nteract, y Stencilia (hasta el momento).

Este tutorial va a ser en Jupyter Lab. 