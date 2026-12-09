# Setting up index.JSON
Congratulations on downloading Flashed! You are one step closer to completing your exams.
Make a new file anywhere on your system, it can be called anything but make sure it is a `.json` file. Then, copy this skeleton structure into it:
```
{
  "subjects": {
    "SUBJECT": {
        {
          "question": "QUESTION",
          "answer": "ANSWER"
        },
        {
          "question": "QUESTION",
          "answer": "ANSWER"
        }
      ]
    },
    "SUBJECT": {
        {
          "question": "QUESTION",
          "answer": "ANSWER"
        },
        {
          "question": "QUESTION",
          "answer": "ANSWER"
        }
      ]
    }
  }
}

```

## How to modify
If you need to modify the questions, or set up new ones, here is how:
- Find the subject
- Add the new card by writing:
```
,
{
    "question": "QUESTION HERE",
    "answer": "ANSWER HERE"
}
```