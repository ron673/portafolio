# Portafolio de Roner Rocha Moreno

BIM, diseño computacional y desarrollo de herramientas para Revit.

**Ver el portafolio:** https://ron673.github.io/portafolio/

## Qué hay aquí

- **Una torre paramétrica interactiva.** Cambias giro, cintura y módulos; la geometría se recalcula y los paneles
  cuyo alabeo supera la tolerancia se marcan en rojo. Está escrita en JavaScript y Canvas 2D, sin librerías.
- **Proyectos de geometría compleja.** Puente Belice II, estadio Nissan, 25022 Ferguson Slide y Hospital de Villazón.
- **Modiq.** Mi suite de plugins para Revit en C# y WPF.

## Cómo funciona la torre

1. La planta es una superelipse; el radio varía con la altura (cintura) y cada piso gira según una curva suave.
2. Cada panel es un cuadrilátero entre dos pisos y dos ejes de fachada.
3. El alabeo es la distancia de la cuarta esquina al plano que forman las otras tres.
4. Si supera el valor admitido, el panel no puede ser plano sin ajuste y pasa a revisión.

Todo el código está en [`index.html`](index.html).

## Modiq

El código de Modiq es privado porque es un producto en desarrollo. Puedo mostrarlo en una entrevista.

- C#, WPF y API de Revit, con un mismo código para varias versiones.
- Pruebas automáticas por plugin.
- Servidor MCP propio para conectar Revit con la IA: la IA propone y una persona confirma.

## Contacto

[roner673@gmail.com](mailto:roner673@gmail.com) · [LinkedIn](https://www.linkedin.com/in/roner-rocha-moreno/)

Las imágenes de proyectos pertenecen a sus respectivos titulares y no pueden reutilizarse.
