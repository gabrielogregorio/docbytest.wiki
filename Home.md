## Introduction
This is a library that generates the documentation of an API based initially on integration tests with supertest!

🚀 [Example in pratic](https://github.com/gabrielogregorio/docbytest-example-api)

## For NPM/Yarn users
Do you need install docbytest and docbytest-ui

```bash
npm i docbytest
npm i docbytest-ui
```

or

```bash
yarn add docbytest
yarn add docbytest-ui
```

Use [docbytest example api](https://github.com/gabrielogregorio/docbytest-example-api) for reference for project.
### Write your tests
Create tests with this pattern
> use 2 spaces in your code!!!

```js
/* 1 is order show cases*/
describe('[1] 🙋 Suggestions', () => {
  /* doc:
    your comments from suit
  */

  test('[doc]: ✅ send suggestions', async () => {
  /* doc: your comments from all tests */

    const suggestionId = 123456
    const res = await request.put(`/suggestion/${suggestionId}`).send({
      title: 'new title',
      body: 'new body'
    });

    // success example
    expect(res.statusCode).toEqual(200);
    expect(mock.body.id).toBeDefined()

    const mock = {body: {...res.body, id: 123456}}

    expect(mock.body).toEqual({
      id: 123456,
      title: 'new title',
      body: 'new body'
    });
  });

  it('[doc]: 🚫 block suggestion without params', async () => {
    const suggestionId = 123456
    const res = await request.put(`/suggestion/${suggestionId}`).send({});

    expect(res.statusCode).toEqual(400);

    expect(re.body).toEqual({
      message: 'bad Request'
    });
  });

  test('tests not docs', async () => {
    // ....
  });
});
```

### Example CI in Github
*   [ci tests with mongoose db](https://github.com/gabrielogregorio/docbytest-example-api/blob/main/CI/ci-mongodb.yml)
