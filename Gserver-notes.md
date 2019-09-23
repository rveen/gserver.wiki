# Mathjax support

Include this in the HTML header located in .conf/context.ogdl:

    <script src="https://polyfill.io/v3/polyfill.min.js?features=es6"></script>
    <script id="MathJax-script" async src="/static/mathjax/tex-chtml.js"></script>

The polyfill feature is only needed if you want to support older browsers. It is a dynamically generated page so it cannot be copied to a local directory as the mathjax files.

Look into the 'Reducing the Size of the Components Directory' section of the Readme.md in the mathjax zip for reducing the files needed in a depolyment. For the CHTML component to work these are text-chtml.js, input/text/extensions, output/chtml/fonts. Add a11y and sre if you need speech generation or semantic enrichment.