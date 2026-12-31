# homepage

## Prerequisites

Install [mise](https://mise.jdx.dev/)

    brew install mise

Run mise

    mise install

## Rerender website

    rm -rf resources/_gen
    hugo mod clean
    hugo

Don't use the hugo option `--ignoreCache` as it will fail to render the images successfully. 
