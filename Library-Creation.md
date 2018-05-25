
After Creation of angular project we need to create a library as tssforms library.

To create library use "ng g library tssforms"

When you create library by using the above mention command a folder name projects will be generated.

The generated project folder structure will be like.

Project

* tssforms

    * src
        * formly-ui-bootstrap (Here we are adding folder).
        
            Generating two components in the src folder by giving the commands.
            * "ng g c tss-form".
            * tss-form
                * tss-form.component.html
                * tss-form.component.scss
                * tss-form.component.ts
                * tss-form.module.ts
            * "ng g c tss-multi-step-form".
            * tss-multi-step-form
                * tss-multi-step-form.component.html
                * tss-multi-step-form.component.scss
                * tss-multi-step-form.component.ts
                * tss-multi-step-form.module.ts

For html and css file you need to generate it manually.