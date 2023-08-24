This page clarifies how the monorepo is organized.

It will cover the following topics:
1. The `apps` directory;
2. The `libs` directory;
3. The `libs/shared` directory; and,
4. What to strive for when organizing code.

## `apps` directory

The `apps` directory contains the different programs users will interact with. 
For example, a front-end app or an API. It may also include the code responsible 
for testing these programs such as end-to-end testing or Jest. While the monorepo
lives to deliver these programs, this directory shouldn't host more than 10% of the
code. Its content should be limited to what cannot be shared between applications or
what is essential for the application to be. The rest of the code will live in the
`libs` directory.

This directory should strive to be minimal and highly modular; such that, features will
be easy to implement.

## `libs` directory

The `libs` directory is responsible for hosting most of the code in the monorepo. This
also include application codes. 