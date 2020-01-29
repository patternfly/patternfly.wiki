We do not officially provide support for IE11, but we do run some PostCSS transforms to create `patternfly-ie11.css`. Occasionally builds will fail like this:

![Failing build](https://user-images.githubusercontent.com/5385435/72816193-c8526e00-3c35-11ea-8ca0-b8811c8c1532.png)

Usually this is because PostCSS cannot resolve the order of your CSS variables. Try changing their order.