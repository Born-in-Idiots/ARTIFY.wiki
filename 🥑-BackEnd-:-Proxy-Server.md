# BackEnd Proxy Server

### 1. BE <-> BE_p Interface API

(1). API Input 
```python
{
'info': {
    'language': {
        'from': 'en',
        'to': 'ko'
    },
    'params': {
        'OPENAI_API_KEY': 'user_openai_api_key',
        'temperature': 0.0,
        'top_p': 0.1,
        'frequency_penalty': 1.0,
        'presence_penalty': 0.0
    },
    'template': 'sample_template',
    'template_variable': 'sample_user_instruction'
}
}
```

(2). API Output
```python
{
    'uuid' : 'unique key',
    'content' : {
         'before' : 'user instruction',
         'after' : 'translated user instruction'
    }
}
```


---


### Example

<img width="785" alt="image" src="https://github.com/user-attachments/assets/9d2097a5-091c-4407-8d1e-11e62b5e3ded" />

(1). API Input Example
```python
{
    'language': {
        'from': 'KOREAN',
        'to': 'ENGLISH'
    },
    'params': {
        'OPENAI_API_KEY': '__personal_openai_api_key__',
        'temperature': 0.0,
        'top_p': 1.0,
        'frequency_penalty': 0.5,
        'presence_penalty': 0.5
    },
    'template': '''Please translation followings:

                   {passage}

                   yours:''',
    'template_variable': {
        ‘passsage’ : ‘아 디자인은 왜 씨발 이렇게 어려운거야’
    }
}
```

(2). API Output Example
```python
{
    'uuid' : '__unique key__',
    'content' : {
         'before' : '''Please translation followings:

                   아 디자인은 왜 씨발 이렇게 어려운거야

                   yours:''',
         'after' : 'ah.. why the task of design is too fucking hard'
    }
}
```