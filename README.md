[English](#english) | [繁中](#繁中版)

---

<a name="english"></a>

# Lecture Audio Automation System

An automated pipeline that transcribes lecture recordings, generates structured notes and quiz questions, saves them to Obsidian, and emails the result to Gmail — without any manual steps after the recording ends.


## Motivation

There is never enough time to organize notes after class, and recorded audio sitting idle on a phone is a waste. Once a recording finishes, this system handles everything: transcription, note generation, Obsidian storage, and Gmail delivery — zero manual intervention required.

## System Architecture

![Lecture Autonoter system architecture](docs/architecture/lecture-en.svg)

<details>
<summary>View the editable Mermaid diagram</summary>

```mermaid
flowchart LR
    REC@{ img: "data:image/png;base64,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", label: "Windows recorder · recorder.py", pos: "b", h: 61, constraint: "on" }
    INBOX@{ img: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAFgAAABYCAMAAABGS8AGAAABgFBMVEUAAAD+2XTps00kNz0eMjwpO0AAVVUkNz3+4XdVWkl0akY2RELXu2qykky4gCTTpksmOD0AAH9CSUAmNz0zODoWLTolNz3DjjDesFAmOD0lNz2NfEopNkQAf3+nikg1QT/qym+RhFNjXkIoRkYnOUF6dVC4pWMmOEDHkzZVVVXDrWYtLTnbw221fCDhrkwAPz+dkVxcYEzCm0omOUAfNz+vn2GzeR8AAP8AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADeE+bHAAAAYHRSTlMA///9/v4DVf////7/////cwL/rAv90P//MY3/FAL//v///wov//9V/wP/Df///wT///+GIP//AQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAACnC5gqAAADE0lEQVR42u2YWZeiMBCFMZWAgA4ohB5xQdu11+nu2f7/P5tKsBUwtgzl9MMc7ivnfCek6t5KYlmtWrVq1aqhBkYRofY/W+5k5IRGOTRumIA4o5TwO3EkBBjFAURofWuGvbNShfWHJuEHMWpKdnBlw1lg1AzBsGq4E5GAYcDOaMxBJJNG3CUIPmZn5SE5imO7hirgFe5j/zyYuUhO/369v63RBXAwxN4IV85lxRVvXACzN6gpscUWK3Qx1n32EZjN6oKjch8nHxZPt0YjsHUZzIL+Zbn8FCzXjC7vBBwJ6V0BfPuZYH57RfBx6KTXAZ/uMYLdfcN6BGHEJmmafh8dx4fgebrNJOdAkho5cMhC5x2MQQacJkUfHcH7PHZxjry6FL36mA/7LBpYI5xMCvycYRp1aFrLQwWnCpwpcB/3qNelgT15yG4Nhrc8xPw5jTvHwAgPXYFJL/vsGccbd2kL7vb0UB8cAlmBlXXAI4I3EuBHcYRwTPoAh9sLcYsXvDjSJ3kgBxnwDYLZ7sagHatVu5Kt4xyMTQGqdjdPXwz6tasD1rU7zNQlxhvm5kLCUIF3RvBTUKcpfDVQ42JuesrQ3NOfWfD1RAGr2RR4HrMrYBfkgtgUfTyOLY9XhDw30dCyTwSPpUjQce+1U7npsgB/454I1oYugPWKlaF71zD0oLhiyPBQwt0O0dC+MvSxjVUgZ7opiDtxj4aOi2C1YmVoalO8YO0einc8vCvADGfhhpgU6/KctlVuZguEE2unDF28vOVgD5uCyO1g7Rwrrhy9cZASm6LT0xPaLoFxTgNfE7vtJ4InR3/swUA3tEp5a1A5Iavr7YZu6Ki0xXYO9h+75KYISzuRg7k7pxvaKW3FVF16QZINXTy2FcB8TE15KSCugPW7ArEpOuNyUugREoorGBpHfxKbwHO6oaPqTX0r6Iaeg+GR4AGPLERDdza6Ke4qbyF4OcXadZsrN/Ty5BlLJcVjj6JHfWyrvFjoo7dPlN7i2FA8utDQpmchupLY8LTphA5R4Xb5qY/HU5usafsE3+p/0x9z9FqpNMNlNQAAAABJRU5ErkJggg==", label: "Audio inbox · audio_input/", pos: "b", h: 61, constraint: "on" }
    FLOW@{ img: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAFgAAABYCAMAAABGS8AGAAABgFBMVEUAAADsS3H/f3/pS3L/AADqS3HqS3HqS3DpS3H5UHj/AP/pS3H/VVXqSXF/AH/tVHX/AH+qVVX////6PXrNNGj/Vaq/P3/YSGzUVVXMZmbnUXP/Zmb/Pz//AKq/Pz///wB/P38AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABtR6IXAAAAYHRSTlMA/AIwAU3PsIv/AXEDFQIRAgMBBQUDBAgGBSwFBAMEAQQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA2HOFUAAADO0lEQVR42u1XaXekIBBsoREE8ZxxNtnz///KbTkUj2wmo9/Wei/JG8MU0FQVLcCFCxcuXLhw4UvAktFvVuLJvM1EyE7lJTZupJSG0xwn8t6By6zIMvqRHNoT1yuyGYbmOYuXZynEkTqjbljAvbS5I6Qae+YaX9UGDouPYixvTuc2lpqgYHiNVwPcLBcT3IIt/GA9uMXndhzydZTwMDJbQcGN/vUNzPjhNWVo4Hm2AdfOecg9cflCfeF9hzfjlSPWLxPrzu7xhlI8YinYnCHkdmTtUidVWyFolsqyBeVtwGdIT4axSrlFPQ2PE1QJySSaObM69AvmC7l5X9D8XiBm+qbLECXVmCHzJhCsUFIqkSRL6VkElLoKaMveFyeX4e9kkDII22fIEA8JTB6eqjrO9x3M6AbL2o8tPVU4zZAiOp2CW81PyVY6jFVELO+Ay7DIi4QghFCzyKY4oWeYkNfQjdOxB+2ikE4CqWWsyvxwOa0Xsc5ChsQSlX+qfjVbodiNserN79qsdUpHwIVSi+PovX7keM7uUAsxPr6t1ep1wIMmupW8qzhTFQ9fe/3QVu+aduSWTPnCzcYBXNCi/N72MiaE6PpIDeUHLRNU9gR8LnwaVd7dmFj9M96nQjES+3BqxBPEYlPhf1xYhvLj+VLgE6WIh2fhZ9PAuzsbS1jXpDDW1tx7USb2YKzRFWN6rycwWbyyfIY4ufXrO6J2o+1Sbjjpud8Gd8irJEMYwx8bg0CvUd9i4YaYJy6njHjQ5fFZW7Bn6UL2bo3YvMnZ0owuv2h5sSsMkc0ZEryODSYhJOtQ1jIJIYQ6qZfS1d6aY2wqC7/mAA/fyw3E40piEzsri0WxtlppdzJknG+g+KenduKNQU9GpSZikX/7rdUkl1YvarQ58g7r6WqyK93kttu2VtgyrXXLNm06al0uL1N/XrQ7tfX6gT5Tszr/wJCFeaVPSRoWnn9IfOg9Qcf2/Wzicb9C7hMf7OX1aGW+vWT4oRrP+qtXvPLGfh9/X9RN702YGuSc96VuaWnqNzs4B2MIzczqxNdd394VY3jtxuYRSbugV/tBfwjDJrBOe90dGLWKpYYLFy5cuHDhP8VfEA8c5Equ3voAAAAASUVORK5CYII=", label: "n8n · Workflow orchestration", pos: "b", h: 72, constraint: "on" }
    ASR@{ img: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAFgAAABYCAMAAABGS8AGAAABgFBMVEUAAAAjNTqb2OPx+vooO0F0ucwxSVAlOD0AAH+OxtGW0dxyqrhZkakbLDJIaHIxOTolNz1AW2O3xcU7W2kmNz2QnqHK1tZki5NThpwmOD0mOD1tm6UlNz0eMjmaqKpPcXmDt8LqiWVQeYah4ewAVVWg3upVVVU5U1wbODmuu73X4+Jpk5wqNUQmN0BEVVri7u1SSkYgLzQAAFWCkZRyV00zM2Znd3uAs70mOEAkN0EqKiqMYlNtrsAAf3+yv8E/YmwA//95wNR/sbtbkJ8nOUAqVVUqKlXNfV9/f3+xcloA/wDAzc4kSEgVKj8AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAB2WQp1AAAAYHRSTlMA/f///v//dwL//////v8Lzf///6z/////Uyv/j/3///////8D/wP/Cv///xNI/////gP//wX//5A0Bv//Av//Af///9IGBv8C/wH/BwwAAAAAAAAAAAAAAAAAAAAAAADaJkV2AAAE+0lEQVR42u2ZeXubOBCHGaqAASNkmyQFXwTHsRPbuY+m7fbu3vv9v87OCLCxa87SZ/d5dn/5Iwak14M0MxrJilJeDw/Kj5DnorzGsfNXwFDwat4weMBgiAI2aJJ6qngAcP3mzTX+8/CyKTlk8PUJ6ppMdhq02WXDewLfD5nb6BCnwE0OsqPoDLRfTk5+Y8D0BofiJ8XHWWP3NHfg42WD0hn5G/qy3nSE6MDQaNCbD2lfAAi/ee4pega62mnz5BaBW03B1rptRWD6kKim6+7JQ/uCw6k4oNjD9zw9LRfA3brheb4TNy6NdRDDdgV7brm6Uxp9qjgyq0MJUTNElyT7X4hqM61QzCb2l1Lefat40ljeD4xCBX0uzfawW/GiSa/In9TJVC3UdKo+ERoKF9kzxSdzj9ddzUytmxyT0T52zfdfgWBrolbQpI9g4RSvxrBYc00jsDIUGInN5gRtxtjJjUQfmM0TrDWmic8QPhpbSUt+wyDPNb6SwSyQZqgGL3ZjbqjS7oCRyX/mpAcc4XE034FmM7CBZYoe2loQ+c4YRzk7cTz4HraN3s/QqNvdqJup0R19tWZEo4YfPX9/0ei7gtaeuCW32fDx4kWuLh6HyYygHSjh+nvXNBlxMwm20N7HF4V6REPlGxqzJHHsxsUqyjkMOnI2cOK0i2LwBRoqTTY7EANW25FCcaHxENtJML6ZPYr7no+6V9u4q+7oPP7WkR2NHYJBC7n2TaRgILOw3e7FYHQfeBf11Gzbvuymud1LvKVF3/sOIvckcK/dDhkF91bmQYNfbsAWXh5Rx0PpcDZLkbt4Sc52SBdHaKO1Ab/Ey3Q+asnaLAXG6Jdg6kd/Nt+A0V/kzaQB9LfBeiq2M8Ej8lSN6EcJ9wjiW3IS6oLvbJkUkPLHeiRwcGQKkWPxr7P4h41xGa+oBy7y4/rggsirCv7E1uB80SR8qgAOAIbnZcDnQ4CgAtjEJHRXBnyHScisAFbHN4yVGIsjxm7Gajb4mySkPuEeqXNVxL3q4D7qSc1OQjJtAm+3eQKehrg0XRYM8/klLk3hNAFH/XfS5hwTPetxXGB60ZpnUoABPz7M1DFRbB6VLQa+64z3ECLm20vTc7y0JIsplhVYog7zigp8aPOktRbXy/C8W8R50QlK5D1SC62oXtEWSdsgWkvZvrLTH7hC4FeuK82JseCdWVbNPevwhTHZVJwMhHAHGXXW0nEZzDYFKvbLLrrl46QunAFznWVOiUVV92JiqpVkThZx7Z1dyz6IdS1UnivrMfHzbcFGgUHPVM0qXBoIWOXXx2ey8uZGhZJ+YmAVxAa/nxXtdXH+QLPUaTnsVLXQK3HmindNSyF3Y5ZZZtdkWhR/TCzL7PSWLi1pTOPHG4XhOFYYpm5z2kLiocCy5GZaF+U2vNGmV1Q4znH09YY8rnt39s+px7pT6bDCWQ1cDHEhUTeQDma8lOU7hrA7WDlVjyzI9+ZzXeaasJ/e4fVDmZ285V9nSg21HEdu+8hBDnYkXUE8o61OrfObFqV/CA/2KCTyvPbRE66EMD7YqzHsrm7l9eE1Gjw7yBDmB/H6Q/1j7s8f93M/fq59+B2d7R5kSqt/4ouJ7n02+H39HwIwz/FsMIe6p+q0qcwHC+e/BH6bdSb09vvAeceE3wXOz/H1wL/Kk6cckR+f1fupbaXnatX0T3CNntHvk/K//ln9Da0nh5Ujh9m0AAAAAElFTkSuQmCC", label: "Whisper · Local GPU transcription", pos: "b", h: 68, constraint: "on" }
    RAW@{ img: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAFgAAABYCAMAAABGS8AGAAABgFBMVEXEIyDcLye9KhXGKCf4sQj5a2vDIyPbQi1jarwA/3/8vgU0nlv/wwl/f2o5ctyGrjOqqgAAAP+xMUD///9EhfNEllFhsz9ee9hGf+zMM2ZVVarrQzTbfSYA////mQAA/wA6iPwzp1WqVVUAAADqQzVChfUzqFP6uwPFIR7/AAA3s1j9xAI1p1NChfXJIyBVqlVVqv9/f/8Af38yp1NChvTYMyryex3pQzXrQzXoPTbrQzT//wD/fwDmRjTKHRbnQzVChPQzp1M8iPzFIRz/qgD5uwT/VVX/VQD0PjnmQjX8vAF8WZb6vARcq0KFsTNChPJMfeIzp1OxtCHYuBGZQ2aqAADEIR76ugRDkv9hbcEAf/+/Pz+xMD1/AAD7vAPTNDQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAApORoBAAAAYHRSTlNXoAvWbQYkGfQCmBAbBBD4AwH/AVqG+Io2BQOf0wEFAXJaAwD+/v7+/gH+/jw8/gMDAgJ2dv7+c9b+qQECGf5Ew8P+NwM5AwMMORD8tPz9uP64/v79A7ZH//8CBP0C1wl+nCIBAAADXElEQVR42u3ZCVPaQBQH8ID32fu++8KSBaX1aEMTQECNiAoF61Gt+v2/Rd/mIAnZ3DjT6eTNxBkT58ebP7vJbhTgnkrI4AzO4EgwpWkxVfXCppocN1FVpU5Y92Z38/jzLJm7h0d3f5lZqg0jK+SmJEk6F/JwlqBp9SF0p4+LxeLt4gX+ZsEU8rkKloTHFJ64ievWAC5uy+VysYjHYleXBZZD/rwimVWRhGuI2bOK7RZRNap83GV5Mxhsl9G52VjfIa1B93jE6jLoMAVBchWLI7qM3WEMRWeVL/C7FODmztWwEccT0KK5GjyaLrtdbPl9DQQKu5KnvilzkI/i5qGe+z7mYi2DKpzBbsULi9UdFl7YaKCwUxW9cHkfYcqHRVEGOAh28bIsij+48J4/LCr1wO8Qr9UVMQnM4vAf0ngBY0gGYxwdP5lCRzb+JhEsKh1+0AfQUcQ0MIujRjmTzYghDK74w/ro6Ljdjj4awuFZNtf8YTY6NEfTVDNGQxj8Gl4eSY1KAKyPjprjFmnH4AP31uCL8BXWL+f/NNxxuGE9jtrIld3XPPDpScmEC+2fvxquOMZha7JYkyIIHhIygrGOKs44PLB+78Aai4ED94gbbv9+7IjDC2MceCPVZO95F3x6QsZgdxw8GOPwxDAODwnxwIV2246DC4vVqhgM9wgPZnFYo4MP82sEGzHwYDuOJPCQEF+40DZHRwK4R4JgM474sB2DH2zEERceEhIKszgaMeEHJAqM9PxUDFh8+5xEhAuXL3LR3dyzUmS48BHkqK4MWzHgbYDDahS2egg0HvwK5pRwV5mBlZgdb+AqWQ6PAbTNuDBwb77jMVCIDwM9gHpAHLjkYE/vBDB7wPnHIZvLr0Qw2+bw48AYZowlQTKY+/Q0nq3WfjAhDPAZvJNFdqwzEsOsafdkMUZDephtYJxxvLmDa8fFNLC5JxjF4FrYpoLtdSvGoLlXtelga7Jw1uEpYX02yBjDDEwaNuaZd0eSHsaga5ydzgRgfmVwBv8L8MY9wGQNFgTYWO1PGC4NllbwLRav5ZQdr+FZfKF3BevNsdVmGrjUYq7+bvMdrG73m/2mVf3mU/y0yPCn1qBl1aA12FqCD9bb2MjtRasF+/3x1QTpzc3svwoZnMH/H/wXOvd7vRXOWzsAAAAASUVORK5CYII=", label: "Gmail · Transcript email", pos: "b", h: 61, constraint: "on" }
    GEN@{ img: "data:image/png;base64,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", label: "Gemini · Class notes / minutes", pos: "b", h: 61, constraint: "on" }
    VAULT@{ img: "data:image/png;base64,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", label: "Obsidian · Local vault", pos: "b", h: 61, constraint: "on" }
    MAIL@{ img: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAFgAAABYCAMAAABGS8AGAAABgFBMVEXEIyDcLye9KhXGKCf4sQj5a2vDIyPbQi1jarwA/3/8vgU0nlv/wwl/f2o5ctyGrjOqqgAAAP+xMUD///9EhfNEllFhsz9ee9hGf+zMM2ZVVarrQzTbfSYA////mQAA/wA6iPwzp1WqVVUAAADqQzVChfUzqFP6uwPFIR7/AAA3s1j9xAI1p1NChfXJIyBVqlVVqv9/f/8Af38yp1NChvTYMyryex3pQzXrQzXoPTbrQzT//wD/fwDmRjTKHRbnQzVChPQzp1M8iPzFIRz/qgD5uwT/VVX/VQD0PjnmQjX8vAF8WZb6vARcq0KFsTNChPJMfeIzp1OxtCHYuBGZQ2aqAADEIR76ugRDkv9hbcEAf/+/Pz+xMD1/AAD7vAPTNDQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAApORoBAAAAYHRSTlNXoAvWbQYkGfQCmBAbBBD4AwH/AVqG+Io2BQOf0wEFAXJaAwD+/v7+/gH+/jw8/gMDAgJ2dv7+c9b+qQECGf5Ew8P+NwM5AwMMORD8tPz9uP64/v79A7ZH//8CBP0C1wl+nCIBAAADXElEQVR42u3ZCVPaQBQH8ID32fu++8KSBaX1aEMTQECNiAoF61Gt+v2/Rd/mIAnZ3DjT6eTNxBkT58ebP7vJbhTgnkrI4AzO4EgwpWkxVfXCppocN1FVpU5Y92Z38/jzLJm7h0d3f5lZqg0jK+SmJEk6F/JwlqBp9SF0p4+LxeLt4gX+ZsEU8rkKloTHFJ64ievWAC5uy+VysYjHYleXBZZD/rwimVWRhGuI2bOK7RZRNap83GV5Mxhsl9G52VjfIa1B93jE6jLoMAVBchWLI7qM3WEMRWeVL/C7FODmztWwEccT0KK5GjyaLrtdbPl9DQQKu5KnvilzkI/i5qGe+z7mYi2DKpzBbsULi9UdFl7YaKCwUxW9cHkfYcqHRVEGOAh28bIsij+48J4/LCr1wO8Qr9UVMQnM4vAf0ngBY0gGYxwdP5lCRzb+JhEsKh1+0AfQUcQ0MIujRjmTzYghDK74w/ro6Ljdjj4awuFZNtf8YTY6NEfTVDNGQxj8Gl4eSY1KAKyPjprjFmnH4AP31uCL8BXWL+f/NNxxuGE9jtrIld3XPPDpScmEC+2fvxquOMZha7JYkyIIHhIygrGOKs44PLB+78Aai4ED94gbbv9+7IjDC2MceCPVZO95F3x6QsZgdxw8GOPwxDAODwnxwIV2246DC4vVqhgM9wgPZnFYo4MP82sEGzHwYDuOJPCQEF+40DZHRwK4R4JgM474sB2DH2zEERceEhIKszgaMeEHJAqM9PxUDFh8+5xEhAuXL3LR3dyzUmS48BHkqK4MWzHgbYDDahS2egg0HvwK5pRwV5mBlZgdb+AqWQ6PAbTNuDBwb77jMVCIDwM9gHpAHLjkYE/vBDB7wPnHIZvLr0Qw2+bw48AYZowlQTKY+/Q0nq3WfjAhDPAZvJNFdqwzEsOsafdkMUZDephtYJxxvLmDa8fFNLC5JxjF4FrYpoLtdSvGoLlXtelga7Jw1uEpYX02yBjDDEwaNuaZd0eSHsaga5ydzgRgfmVwBv8L8MY9wGQNFgTYWO1PGC4NllbwLRav5ZQdr+FZfKF3BevNsdVmGrjUYq7+bvMdrG73m/2mVf3mU/y0yPCn1qBl1aA12FqCD9bb2MjtRasF+/3x1QTpzc3svwoZnMH/H/wXOvd7vRXOWzsAAAAASUVORK5CYII=", label: "Gmail · Notes email", pos: "b", h: 61, constraint: "on" }
  subgraph TOOLS["n8n workflow tools"]
    TIMER@{ img: "data:image/png;base64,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", label: "Every minute", pos: "b", h: 39, constraint: "on" }
    LOCK@{ img: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAFgAAABYCAMAAABGS8AGAAABgFBMVEUAAADv1ZglNz0oO0AcMDkAVVUuPD0kNz0lNz0lNz1malt5eWO4qoAlNz0mNz2Lh2sXLDcmNjwAf39VVVXEs4X+4p9yUDBtTjBJVE4AAH8sLEoqOEQkOEA2REVFQjgAPz8nOEEmOUBbYVZucV4mOUA/QTmwo3yimXbiy5ImOEAZTDMAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABc7oDjAAAAYHRSTlMA//v+/AMMRsqv////imv//jACA///////AgkXV///BC3a//92/////4MKAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADWcGQrAAACxElEQVR42u2Zi3KrIBCGFRDQBFBrEk/MPentvP8Dnl3SyXSmVQF1TjvjP520Ffy6sruwbqNo1qwfp4Rz/MZ5Mi629ZfBOgn9rtS7FqcxreW3lNAPkfTGR7KaK6AS0ONT8zG4QgIPvmQKkvZHKsVQahlpIMHza74FM+FDp/aChqFBXIUGpsXni0WK19QQcoJcSuC5kwelBL8JNFqFexDXgZBz8TWOizMMDFiNE7qq+G6kQB+GhnTJYTGpiI5fh46RgKE0zOQnWEpcyW9jlluvCpgUoC0YLP+2po0Ek7cB2D+wjoTqNtcnkQaTC5jmL7yzabuzjBr7d0MEKZbystO1aRBYokWt2w3HJ5Ih3AZCddfu9qdoBxOaAHBhkzlpT3fRlj092wQERR8YwyLxBu9cwLsAsHABixn8c8FJh8LAx48w7cwgBB99S7UG41iLDuGBuGv8ijl+k8RR8uZRFmlJ7+VUv2CidN6VFVDz/FEGduk+T7mdoXhMssy8LB30YjJmj1yHUxUOdrJ/jVexk1bx655gkdBfTEBxSStHrEVXcIPkpUMxwUzsJcP6SwxbiOxjT+1bC5vPZzNlF1/whdHe8zoB8MIXvABwX/qB74LAkoeDV3FbDA4DVybLTDU+2NAcRM3YYHPfO0huxgVjdpHDAV9qqjHBK5NTslmvN4TmZjWmxVlOD+vNZn2g+TX+DeDplsI67/l5dOfZcLMaO9wwQezZaSZI6ZqQuppiE8oYy+IZPC2YkGnAJs/NJOA3Y94mAQ87TLGuuPqCrw51BVZCtS+4Jr2VrG0WkMqPW5HOBsSjYUOZp8k1o/1NHNsc9HPfgrm1DbFAZvXSFbusGXGICayQsQPCyP6SOeiyh6m4EE4NuELiOxNzEr43Sec+y1afqbPOeuvey4u4UCp1kFKCRx5dPa+WpV9/k5euLdv5n0+z/r/+AWyrMPUEfbB3AAAAAElFTkSuQmCC", label: "Lock file", pos: "b", h: 39, constraint: "on" }
    FF@{ img: "data:image/png;base64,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", label: "FFmpeg", pos: "b", h: 39, constraint: "on" }
  end
  style TOOLS fill:#e1eedf,stroke:#9ebe91,color:#344f47
  REC -->|"Remux to M4A"| INBOX
  INBOX -->|"Read new audio"| FLOW
  TOOLS -.-> FLOW
  FLOW -->|"WAV chunks"| ASR
  ASR -->|"Merge transcript"| RAW
  RAW -->|"Generate by mode"| GEN
  GEN -->|"Markdown"| VAULT
  VAULT -->|"Convert to HTML"| MAIL
```

</details>

Workflow cleanup removes temporary chunks and the processing lock after delivery. The lock expires after 180 minutes.

## Technology Stack

| Component | Purpose |
|-----------|---------|
| n8n (custom image with FFmpeg 7.0.2) | Automation engine |
| fedirz/faster-whisper-server:latest-cuda | Local GPU ASR server |
| Systran/faster-whisper-large-v3 | ASR model |
| Gemini 2.5 Flash | Note and quiz generation |
| Obsidian (local vault) | Note storage |
| Gmail (n8n OAuth2) | Note delivery |
| Syncthing | Cross-device audio sync |
| Docker + Docker Compose + WSL2 | Containerized deployment |
| Python 3 (tkinter + ffmpeg dshow) | Recording frontend |

## Requirements

- Windows 10/11 with WSL2 (Ubuntu)
- Docker Desktop with WSL2 Integration enabled
- NVIDIA Driver 580.88 or newer
- NVIDIA GPU with CUDA support (developed on RTX 4060 8GB)
- RAM: 16 GB minimum
- Disk: ~3 GB for model cache

## Quick Start

```bash
# 1. Clone the repository
git clone <repo-url>
cd lecture-autopilot

# 2. Create required directories
mkdir -p n8n_data audio_input whisper_models

# 3. Copy and edit the configuration
cp docker-compose.example.yml docker-compose.yml
# Edit docker-compose.yml — set your Obsidian vault path

# 4. Build and start (first run downloads static FFmpeg, ~1–2 min)
docker compose up -d --build

# 5. Verify container status
docker compose ps

# 6. Pre-load the Whisper model (required on first run to avoid timeout)
# Open http://localhost:9000/docs
# Execute POST /api/ps/Systran%2Ffaster-whisper-large-v3
# A 409 "Model already loaded" response means success

# 7. Open n8n
# Open http://localhost:5678
# Import workflow.json, then link Gmail and Gemini credentials
```

## Configuration

### docker-compose.yml

Replace `YOUR_OBSIDIAN_VAULT_PATH` with the actual path to your local Obsidian vault:

```yaml
volumes:
  - "YOUR_OBSIDIAN_VAULT_PATH:/data/obsidian_vault"
```

Other variables:

| Parameter | Purpose | Value |
|-----------|---------|-------|
| `user: "root"` | Bypasses WSL2 ACL restrictions when mounting Windows drives | `"root"` |
| `N8N_USER_FOLDER` | Must point to `/home/node` after switching to root; otherwise workflows disappear | `/home/node` |
| `NODES_EXCLUDE` | Exposes Execute Command and other nodes hidden by default | `[]` |
| `N8N_RESTRICT_FILE_ACCESS_TO` | n8n file access whitelist | `/root/.n8n-files` |
| `N8N_GRACEFUL_SHUTDOWN_TIMEOUT` | Gives SQLite WAL time to checkpoint before shutdown, preventing data loss | `30` (seconds) |

### recorder.py

Open the file and modify the variables near the top:

```python
# To find device names, run in CMD:
# ffmpeg -list_devices true -f dshow -i dummy > devices.txt 2>&1
MIC_DEVICE = "YOUR_MIC_DEVICE_NAME"
SYSTEM_DEVICE = "YOUR_SYSTEM_AUDIO_DEVICE_NAME"

# Audio output path
base_save_path = r"C:\YOUR_PATH\audio_input"

# Obsidian vault path (used when creating new category folders)
# Modify inside the add_category function
obsidian_vault_path = r"C:\YOUR_OBSIDIAN_VAULT"
```

### n8n Workflow Setup

After importing `workflow.json`:

1. **Link Gmail credentials** — find all Gmail nodes and connect your OAuth2 account.
2. **Link Gemini credentials** — find all Gemini nodes and enter your Google PaLM API Key.
3. **Set recipient address** — update the `sendTo` field in all Gmail nodes to your email address.
4. **Activate the workflow** — toggle it to Active in the top-right corner.

## Core Mechanisms

### Duplicate Processing Prevention

The system uses `/root/.n8n-files/.processing` as a lock file to prevent the same audio from triggering the pipeline more than once. The lock includes a 180-minute automatic timeout to prevent a permanent hang if the workflow is interrupted.

Manual removal:

```bash
# Windows — double-click clear_flag.bat
# Or in WSL:
docker exec n8n_core rm -f /root/.n8n-files/.processing
```

### Why MKV for Recording

The m4a format writes its index table (moov atom) at the end of the file. If FFmpeg is interrupted before that point, the entire file is unrecoverable (Error `0xC00D3707`). MKV is a streaming format; an interruption loses at most the last few seconds. After recording, the file is remuxed to m4a using `-c copy` — no re-encoding, and the process takes about 10–30 seconds for a 3-hour file.

### Whisper Hallucination Suppression

Silent or noisy audio segments can push Whisper into a repetition loop, producing large amounts of meaningless text. Two layers of defense are used:

**API parameters:**
```
vad_filter=true
condition_on_previous_text=false
temperature=0
compression_ratio_threshold=2.4
```

**JavaScript post-processing:**
```javascript
function cleanHallucinations(text) {
  let cleaned = text.replace(/(.{2,10}?)\1{3,}/g, '$1');
  cleaned = cleaned.replace(/(.)\\1{5,}/g, '$1');
  return cleaned.trim();
}
```

### Why Schedule Trigger Instead of Local File Trigger

When files are written to a WSL2 Docker volume from the Windows host, Linux inotify events are not triggered. This completely breaks n8n's Local File Trigger. Using a Schedule Trigger that runs a `find` command every minute requires no external dependencies and is fully reliable.

## Startup Script

Run `start_automation.bat` after each reboot. It will:

1. Check whether Docker Desktop is running and start it if not.
2. Run `docker compose up -d` from the correct project directory.
3. Poll until n8n is ready.
4. Open `http://localhost:5678` in the browser.

> **Note:** The `.bat` script must `cd` into the project root before running `docker compose`. Running it from another directory causes Docker to mount volumes against `%USERPROFILE%`, creating a fresh empty database and erasing all workflows.

## File Structure

```
lecture-autopilot/
├── Dockerfile                  # Custom n8n image with static FFmpeg
├── docker-compose.yml          # Service configuration (edit Obsidian path)
├── docker-compose.example.yml  # Template
├── recorder.py                 # Windows recording frontend (edit device names)
├── workflow.json               # Exported n8n workflow
├── start_automation.bat        # One-click startup script
├── start_automation.sh         # Startup logic (called by the .bat)
├── clear_flag.bat              # Manually clear the .processing flag
├── categories.txt.example      # Course category template
├── .gitignore
└── README.md
```

Directories (not under version control):

```
├── n8n_data/                   # n8n database and settings
├── audio_input/                # Audio input directory
├── whisper_models/             # Whisper model cache
└── backups/                    # Automatic SQLite backups
```

## Troubleshooting

**Whisper API returns 500**

The model is not pre-loaded, or a completely silent chunk was passed. Run `POST /api/ps/Systran%2Ffaster-whisper-large-v3` via Swagger UI to pre-load. Silent chunk crashes are expected behavior — set the n8n Whisper node Settings → On Error to **Continue (using error output)** to skip them.

**ASR outputs large amounts of repeated text**

`compression_ratio_threshold` is set too low (must be `2.4`, not `1.0`), or the binary field name in n8n is inconsistent. Add this to the Code node:
```javascript
binary: { data: Object.values(item.binary)[0] }
```

**`find` command does not detect Syncthing-synced files**

Syncthing preserves original modification timestamps, so a newly synced file may have a timestamp older than the reference point. Use `-mmin` instead of `-newer`:
```bash
find /root/.n8n-files -name "*.wav" -not -path "*/temp_chunks/*" -mmin -2 | head -1
```

**Workflows disappear after reboot**

Confirm `docker-compose.yml` has `N8N_USER_FOLDER=/home/node`, and that the startup script `cd`s into the project directory first. Compare the size of `database.sqlite` inside the container — a few hundred MB is correct; a few hundred KB means a new empty database was mounted.

**Whisper container CUDA error**

After a WSL2 crash, restoring the GPU context requires a full Windows reboot, not just waking from sleep. After rebooting, re-verify the WSL Integration setting in Docker Desktop.

**Microphone shows signal but recording is silent**

The laptop's hardware privacy shortcut (Fn + Mic key) was likely triggered, cutting microphone input at the OS level. Press the shortcut again to restore it.

## Known Limitations

- Severe noise or total silence can still produce minor hallucinations even with dual-layer filtering.
- The Schedule Trigger introduces a maximum 60-second delay before processing begins.
- Gemini node retry intervals cannot be set below 5 seconds due to n8n constraints (60 seconds would be ideal).
- Meeting mode has no Speaker Diarization support.
- Requires an NVIDIA GPU; the container will not start without CUDA support.

## License

Apache-2.0 license — see [LICENSE](LICENSE) for details.

---

<a name="繁中版"></a>

# 課堂錄音全自動化處理系統

課堂錄音結束後，打開信箱就能看到結構化筆記。

[English](#english)

## 動機

上完課沒時間整理筆記，但又不想讓錄音只是躺在手機裡。這個系統做的事情很簡單：錄音完成後自動轉文字、自動生成筆記和測驗題、自動存進 Obsidian、自動寄到 Gmail。全程不需要手動介入。

## 系統架構

![Lecture Autonoter 系統架構](docs/architecture/lecture-zh.svg)

<details>
<summary>展開可編輯的 Mermaid 架構圖</summary>

```mermaid
flowchart LR
    REC@{ img: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAFgAAABYCAMAAABGS8AGAAABgFBMVEUAAABovMklNjwnO0Frwc4tOjsAVVUlNz0kNz0mW20mNz0wZXUlNz1DcHkmOD1ZpLImNz0AAH8Af39KkJ8uR04qN0ZLipdVVVUAAFVTmKUPPT5Bbnc0VFsnOEAlR0cmOEFgrLhisb43dIV/f39Ie4UvLz8hLzQsLE0A//8XLkUmOEAAfwAnOUEAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADDx/KVAAAAYHRSTlMA//r+/wwDzEf/rv9w/y7/jwIC//4V/wMD/wf//0kHL////wL/EP4IAQuLAsAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAtO4+3AAAEGUlEQVR42u2ZC3OiMBDHQ0IChhiDp1jwVftu777/57vdBHlcpYZHp72Z7tQRFH4u/2yS3S0hP9bTlpzjG+fLSbFp58koE/DSykgwozScbKYir1VEWWk0UutJoDekUECllcGxKuDj0VwtLXa1S+bzZLeyaKnHkm/IMUJukgVhEMJfkCVIjo7jyIJoCthZDszSwjDfAZpqMirwdATcbVBhLTrYAjnSY2bFK3IfWliLfkDy62CXN0SBvtt3XCBvQWc1PJ45aDkLLtoOvuKDI0KBEHl4iRvmIIYaGBlLDgonGGW11eQEVB62Ii0h1CjNwkX+62xZXoMz+HJYyHFUYhUEyaxhdxX5tEIt+CCwYXQXLprcWVK7DMNnyLDxk1biLKntrh5KFFkODAsAz8N/Z111NB8MxqCYd2AdOOITgYNpwRfjeArwomGTgWEFumtExSwLJwN3xvGkHieTefxpGn9qVHxaHH8W+IO1YlxUNFe3JP8P4vjUsYMMAactjU95dmHPa4HTL45jHfN+4XaIvfK4I26S9/7gewFb2NFDX9j0o3Ufj4sIE4HUC+xukNfAsnAO+IPXjV36I7ArfXqDjc0rusAJjoU/mBBFHdhmQqug06oUC8BUeUTFnjqNOYkZZYsOl8MFpLixBYPGdO8TxpBGHm01inn3Qxf4ocy8BcQn5p0+aTxeJzCPhdHbdSmxw7FbusKKeiX3AGb2GVPUgmaXM/rMXpWWinmBH+tBximyuqQyKlxODxdGjx7gFwiGqKya9gwD4305hiHBdJkdgyPmxTORLx9NQMSBzKd/yOEJBIYgFi6MqV9q70qP2N1lx4+u8tZ6GeZQqcPI/Xa/rXyLkQ2BsvycUqccyWx7Wy/Jiy02ACRPq/ScRV6lpEAtYMTLaw+oBmVJtrgFW2QJnjFzINUwoBLCa6XHuJCbatdxfZAntgJjT64T0tq/fDcS53Kj7OQGGzfn/gqjhreKV2+HiUA3YEBqp7WSZVOISmw3pWchNLYBCuHd/ohZa6e0C4fex/Fe8/K0FoLtfR2GO+9hkjSLLdFQkYtWwcbMfZ+699necu0q+/ObfimLfUizJkXXJQVZGydY2rMrRtEd3kUuCE4d7DmlfftXMZKjfWuwGoO5x0c6T/3+HSwIL9wceMOtFAdSS/zZP3pYz+3ZrhP07d3t+g27cUyuh/iLOuNsRrQ0cRVvPDbSfarIiG7h2lgIvCLo8UKnN3JnMK/H9mS1OfdiGasOqNFkfFOaxzI6r0K2gSxRGDFFuxsyYKUMgo1S8YGQCbjldlVuFbJxOo1tOOcIhrcNmdokG9y2+gF3BoOorRACwfagsuV381jHLYNlImp/MmxeHyS9anJI+W//A/Kx+VSklzy+DpZ8Co3fmybfzFJxxdKvcOsvvI494BqDCBgAAAAASUVORK5CYII=", label: "Windows 錄音 · recorder.py", pos: "b", h: 61, constraint: "on" }
    INBOX@{ img: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAFgAAABYCAMAAABGS8AGAAABgFBMVEUAAAD+2XTps00kNz0eMjwpO0AAVVUkNz3+4XdVWkl0akY2RELXu2qykky4gCTTpksmOD0AAH9CSUAmNz0zODoWLTolNz3DjjDesFAmOD0lNz2NfEopNkQAf3+nikg1QT/qym+RhFNjXkIoRkYnOUF6dVC4pWMmOEDHkzZVVVXDrWYtLTnbw221fCDhrkwAPz+dkVxcYEzCm0omOUAfNz+vn2GzeR8AAP8AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADeE+bHAAAAYHRSTlMA///9/v4DVf////7/////cwL/rAv90P//MY3/FAL//v///wov//9V/wP/Df///wT///+GIP//AQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAACnC5gqAAADE0lEQVR42u2YWZeiMBCFMZWAgA4ohB5xQdu11+nu2f7/P5tKsBUwtgzl9MMc7ivnfCek6t5KYlmtWrVq1aqhBkYRofY/W+5k5IRGOTRumIA4o5TwO3EkBBjFAURofWuGvbNShfWHJuEHMWpKdnBlw1lg1AzBsGq4E5GAYcDOaMxBJJNG3CUIPmZn5SE5imO7hirgFe5j/zyYuUhO/369v63RBXAwxN4IV85lxRVvXACzN6gpscUWK3Qx1n32EZjN6oKjch8nHxZPt0YjsHUZzIL+Zbn8FCzXjC7vBBwJ6V0BfPuZYH57RfBx6KTXAZ/uMYLdfcN6BGHEJmmafh8dx4fgebrNJOdAkho5cMhC5x2MQQacJkUfHcH7PHZxjry6FL36mA/7LBpYI5xMCvycYRp1aFrLQwWnCpwpcB/3qNelgT15yG4Nhrc8xPw5jTvHwAgPXYFJL/vsGccbd2kL7vb0UB8cAlmBlXXAI4I3EuBHcYRwTPoAh9sLcYsXvDjSJ3kgBxnwDYLZ7sagHatVu5Kt4xyMTQGqdjdPXwz6tasD1rU7zNQlxhvm5kLCUIF3RvBTUKcpfDVQ42JuesrQ3NOfWfD1RAGr2RR4HrMrYBfkgtgUfTyOLY9XhDw30dCyTwSPpUjQce+1U7npsgB/454I1oYugPWKlaF71zD0oLhiyPBQwt0O0dC+MvSxjVUgZ7opiDtxj4aOi2C1YmVoalO8YO0einc8vCvADGfhhpgU6/KctlVuZguEE2unDF28vOVgD5uCyO1g7Rwrrhy9cZASm6LT0xPaLoFxTgNfE7vtJ4InR3/swUA3tEp5a1A5Iavr7YZu6Ki0xXYO9h+75KYISzuRg7k7pxvaKW3FVF16QZINXTy2FcB8TE15KSCugPW7ArEpOuNyUugREoorGBpHfxKbwHO6oaPqTX0r6Iaeg+GR4AGPLERDdza6Ke4qbyF4OcXadZsrN/Ty5BlLJcVjj6JHfWyrvFjoo7dPlN7i2FA8utDQpmchupLY8LTphA5R4Xb5qY/HU5usafsE3+p/0x9z9FqpNMNlNQAAAABJRU5ErkJggg==", label: "音檔入口 · audio_input/", pos: "b", h: 61, constraint: "on" }
    FLOW@{ img: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAFgAAABYCAMAAABGS8AGAAABgFBMVEUAAADsS3H/f3/pS3L/AADqS3HqS3HqS3DpS3H5UHj/AP/pS3H/VVXqSXF/AH/tVHX/AH+qVVX////6PXrNNGj/Vaq/P3/YSGzUVVXMZmbnUXP/Zmb/Pz//AKq/Pz///wB/P38AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABtR6IXAAAAYHRSTlMA/AIwAU3PsIv/AXEDFQIRAgMBBQUDBAgGBSwFBAMEAQQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA2HOFUAAADO0lEQVR42u1XaXekIBBsoREE8ZxxNtnz///KbTkUj2wmo9/Wei/JG8MU0FQVLcCFCxcuXLhw4UvAktFvVuLJvM1EyE7lJTZupJSG0xwn8t6By6zIMvqRHNoT1yuyGYbmOYuXZynEkTqjbljAvbS5I6Qae+YaX9UGDouPYixvTuc2lpqgYHiNVwPcLBcT3IIt/GA9uMXndhzydZTwMDJbQcGN/vUNzPjhNWVo4Hm2AdfOecg9cflCfeF9hzfjlSPWLxPrzu7xhlI8YinYnCHkdmTtUidVWyFolsqyBeVtwGdIT4axSrlFPQ2PE1QJySSaObM69AvmC7l5X9D8XiBm+qbLECXVmCHzJhCsUFIqkSRL6VkElLoKaMveFyeX4e9kkDII22fIEA8JTB6eqjrO9x3M6AbL2o8tPVU4zZAiOp2CW81PyVY6jFVELO+Ay7DIi4QghFCzyKY4oWeYkNfQjdOxB+2ikE4CqWWsyvxwOa0Xsc5ChsQSlX+qfjVbodiNserN79qsdUpHwIVSi+PovX7keM7uUAsxPr6t1ep1wIMmupW8qzhTFQ9fe/3QVu+aduSWTPnCzcYBXNCi/N72MiaE6PpIDeUHLRNU9gR8LnwaVd7dmFj9M96nQjES+3BqxBPEYlPhf1xYhvLj+VLgE6WIh2fhZ9PAuzsbS1jXpDDW1tx7USb2YKzRFWN6rycwWbyyfIY4ufXrO6J2o+1Sbjjpud8Gd8irJEMYwx8bg0CvUd9i4YaYJy6njHjQ5fFZW7Bn6UL2bo3YvMnZ0owuv2h5sSsMkc0ZEryODSYhJOtQ1jIJIYQ6qZfS1d6aY2wqC7/mAA/fyw3E40piEzsri0WxtlppdzJknG+g+KenduKNQU9GpSZikX/7rdUkl1YvarQ58g7r6WqyK93kttu2VtgyrXXLNm06al0uL1N/XrQ7tfX6gT5Tszr/wJCFeaVPSRoWnn9IfOg9Qcf2/Wzicb9C7hMf7OX1aGW+vWT4oRrP+qtXvPLGfh9/X9RN702YGuSc96VuaWnqNzs4B2MIzczqxNdd394VY3jtxuYRSbugV/tBfwjDJrBOe90dGLWKpYYLFy5cuHDhP8VfEA8c5Equ3voAAAAASUVORK5CYII=", label: "n8n · 排程與流程控制", pos: "b", h: 72, constraint: "on" }
    ASR@{ img: "data:image/png;base64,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", label: "Whisper · 本機 GPU 轉錄", pos: "b", h: 68, constraint: "on" }
    RAW@{ img: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAFgAAABYCAMAAABGS8AGAAABgFBMVEXEIyDcLye9KhXGKCf4sQj5a2vDIyPbQi1jarwA/3/8vgU0nlv/wwl/f2o5ctyGrjOqqgAAAP+xMUD///9EhfNEllFhsz9ee9hGf+zMM2ZVVarrQzTbfSYA////mQAA/wA6iPwzp1WqVVUAAADqQzVChfUzqFP6uwPFIR7/AAA3s1j9xAI1p1NChfXJIyBVqlVVqv9/f/8Af38yp1NChvTYMyryex3pQzXrQzXoPTbrQzT//wD/fwDmRjTKHRbnQzVChPQzp1M8iPzFIRz/qgD5uwT/VVX/VQD0PjnmQjX8vAF8WZb6vARcq0KFsTNChPJMfeIzp1OxtCHYuBGZQ2aqAADEIR76ugRDkv9hbcEAf/+/Pz+xMD1/AAD7vAPTNDQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAApORoBAAAAYHRSTlNXoAvWbQYkGfQCmBAbBBD4AwH/AVqG+Io2BQOf0wEFAXJaAwD+/v7+/gH+/jw8/gMDAgJ2dv7+c9b+qQECGf5Ew8P+NwM5AwMMORD8tPz9uP64/v79A7ZH//8CBP0C1wl+nCIBAAADXElEQVR42u3ZCVPaQBQH8ID32fu++8KSBaX1aEMTQECNiAoF61Gt+v2/Rd/mIAnZ3DjT6eTNxBkT58ebP7vJbhTgnkrI4AzO4EgwpWkxVfXCppocN1FVpU5Y92Z38/jzLJm7h0d3f5lZqg0jK+SmJEk6F/JwlqBp9SF0p4+LxeLt4gX+ZsEU8rkKloTHFJ64ievWAC5uy+VysYjHYleXBZZD/rwimVWRhGuI2bOK7RZRNap83GV5Mxhsl9G52VjfIa1B93jE6jLoMAVBchWLI7qM3WEMRWeVL/C7FODmztWwEccT0KK5GjyaLrtdbPl9DQQKu5KnvilzkI/i5qGe+z7mYi2DKpzBbsULi9UdFl7YaKCwUxW9cHkfYcqHRVEGOAh28bIsij+48J4/LCr1wO8Qr9UVMQnM4vAf0ngBY0gGYxwdP5lCRzb+JhEsKh1+0AfQUcQ0MIujRjmTzYghDK74w/ro6Ljdjj4awuFZNtf8YTY6NEfTVDNGQxj8Gl4eSY1KAKyPjprjFmnH4AP31uCL8BXWL+f/NNxxuGE9jtrIld3XPPDpScmEC+2fvxquOMZha7JYkyIIHhIygrGOKs44PLB+78Aai4ED94gbbv9+7IjDC2MceCPVZO95F3x6QsZgdxw8GOPwxDAODwnxwIV2246DC4vVqhgM9wgPZnFYo4MP82sEGzHwYDuOJPCQEF+40DZHRwK4R4JgM474sB2DH2zEERceEhIKszgaMeEHJAqM9PxUDFh8+5xEhAuXL3LR3dyzUmS48BHkqK4MWzHgbYDDahS2egg0HvwK5pRwV5mBlZgdb+AqWQ6PAbTNuDBwb77jMVCIDwM9gHpAHLjkYE/vBDB7wPnHIZvLr0Qw2+bw48AYZowlQTKY+/Q0nq3WfjAhDPAZvJNFdqwzEsOsafdkMUZDephtYJxxvLmDa8fFNLC5JxjF4FrYpoLtdSvGoLlXtelga7Jw1uEpYX02yBjDDEwaNuaZd0eSHsaga5ydzgRgfmVwBv8L8MY9wGQNFgTYWO1PGC4NllbwLRav5ZQdr+FZfKF3BevNsdVmGrjUYq7+bvMdrG73m/2mVf3mU/y0yPCn1qBl1aA12FqCD9bb2MjtRasF+/3x1QTpzc3svwoZnMH/H/wXOvd7vRXOWzsAAAAASUVORK5CYII=", label: "Gmail · 寄出逐字稿", pos: "b", h: 61, constraint: "on" }
    GEN@{ img: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAFgAAABYCAMAAABGS8AGAAABgFBMVEWuq63RnJHVtGim0WOZp9lxzHvqb3jbz1BZ0ZaXwprmd4Km2+zr5W4A///Y5Oj7e3txxdf//wBn2Z1/+X+Uyeh/f3/foZ9sr+1/f/+gs/llz5felpoAAP+0ampztf3/AACZs+p8+v/ZzmNezpBqtGqa4KDhi4uxsWPZz1l7sfuRsO8Af393rv1lsrLesdn/AP+E1py/vz/dqXaurqF/f7/4b6Q/v3+x2HHgtm6Ewe0A/wCf1nLnfoXpdXsff//g4JGGxui0arS8vnvZrXh7zMd/vz/GnMDve4DAmMY//38AAABuqfhruNBwsupSxo+JqOhtxo7QyEyLtc3UhZOWqNeOx45YwqhcvbL9//5swarYeY1qvbeqmcmuyG+PzXfGiKcAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAB22httAAAAYHRSTlP++/z6+Pv7+vH/+hUQAQsK9wEdAlUCGN4CF2JZAQMFAWICZ5gDGpYDpGGlApkDEAFRBBgEBAoEYaXJAZNprAMRrwP/XKEEVZX+BAD+/v7+/v7+//7///7/Av7+//7//v6L869/AAAE+UlEQVR42rXZ+1fiRhQH8AECRkJ4PwUFFHRXrW61rl273Ve72/ZiABfBAVT+//+i88gTAhlkvL+gHs/nfM+dmyGZIBCueurqXPy/EbxSCcMYzlIpTD4kw/VU8Z9Y/DCZqsuGIRWLxeJncC4Z/oo/EjhWxTnJ8C78SRMfkh+kwhgXaeB4PLmLpcIpqFI4FqrCldzESdaJOJmLXZlwAa6YO5kMzsgv8uBdoDNB3MmgKrh8QjAuFOPcnQxCyQKWBpOli3N3MplVoSgLLtSLdN2YO5iFzoQiI6HAHx13FvpB/iAFrp8XXe5shvC5HDgFhy4XoX8b8FUGnIJiiA8Ed9Hj49n5pRT4kMIDyyXwMZQ3h3ehStzBYOAEflQa8NumMG1EaOB1iVyplTeD66mkn6sc4w1h2mC3i7ir9BqQ3ASmDebwLBQK2Xnve71eUJuRmMtYJy8tbbWMVrps4UKsbPf+/p7BSgX2XgazgbDLHDTbJXJy1Tgvhy/nXcRZy+0pirbixmgpfAEXXleh5YY7VN5bE84UoRr2xEWm27NdUr08aLV14COAv8LePizk5dWAWlMcPoLLw3A47M6L/N2O0QDQBOGjDFz8Pu8ixlpwxynjuALNsgCc+ZW2YbXrhlk74FMtAM4kABI0rgWbLrr/6R+Y1SlpRlNfAeMLm+WwxaKfpKjt65J6S7akPd0fzrC0++GwA3tcWkpP8XU7nRKly3gRxkSF5H54y4ERWoQVpbOsGF3bw244kyArRtJubTluGPnARDY6K+gKYSpl3YQz9PPz/ps7N/vtmx98axjL4RJdRhobarqZOLH/hoS9s2tr6+npaRttb2974NvblbDJn75l+wfKHCWo6mIJ/ERhUsMhty1XRGbjV9ZRAhJe9e4u8mTCQwozmqsmHEgbFagweM614KEJb6PprQs2AlMzOHP02duKiAUPh5Y8nYODEpObA31h8SIWPLTg8XjsyAGBjU7pOF+xxo0+HmNuRyIW/PxsymMGT4V6YZzmPePmukAs+NmC+3Pw8mYYpYbmuUCcS1q7jphy5NmU+/0+hxciGwssuZo/eS9pZ8tsX3PXgvt9Lo+nC4PhiW0oeey/CdmxtT9YZi88nfrBtmwYlN2rBWz0bUI/c7nftyKvkA3jWJvfjZd8NV1bmT2wn2ywLoDP7YXPl2kuB+0ICx2N2vIy2DC+aPBLU/jrv0nb4YaXyTSuJn7DQs5n3kUi0egy2e2uc8MCcJMz5b4lP9Caj1zS1rzFItWijXZFfliU0x/Wvykk1YZs1G5Gt8vhkgtOf0i+5DYW4DuXudsdjUZumcDErbzsUaFlyV1aI28z0mkyZi99uHkPOwuwGdkIcAMex1pUNuEu74U5cum8//iKPkDm4ECNds0aOb0IdAOfpQuaassjtoBj6n7Z9JGXRM72u11HfhiN0qS0k8Kmxwo52FFdMKlxOrgRIgchtM0eeZz+G3IgA85252BNb8o4bGo5kTmcJ3+Scjx2k3X3YqziE0kHet71U/PQlHUEqbsiq6om7QiSbAp25JG6A1mJx7xtB8ZY3jEv3YxMmQSWeeJ9Ys/yuC34Vkjw8P9E47OsHuAWyIT/M3uhvlu9va8N662sSmRVTeZ0ua+E3rPrWj0gP8iFT/AO6wQuSIZ1NhdqEnTJ8E2OzIW6I/zWTfzVpg44m32FV5vwai9jSeZsVheH/weHyetxcEZxywAAAABJRU5ErkJggg==", label: "Gemini · 課堂筆記／會議紀錄", pos: "b", h: 61, constraint: "on" }
    VAULT@{ img: "data:image/png;base64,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", label: "Obsidian · 本機筆記庫", pos: "b", h: 61, constraint: "on" }
    MAIL@{ img: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAFgAAABYCAMAAABGS8AGAAABgFBMVEXEIyDcLye9KhXGKCf4sQj5a2vDIyPbQi1jarwA/3/8vgU0nlv/wwl/f2o5ctyGrjOqqgAAAP+xMUD///9EhfNEllFhsz9ee9hGf+zMM2ZVVarrQzTbfSYA////mQAA/wA6iPwzp1WqVVUAAADqQzVChfUzqFP6uwPFIR7/AAA3s1j9xAI1p1NChfXJIyBVqlVVqv9/f/8Af38yp1NChvTYMyryex3pQzXrQzXoPTbrQzT//wD/fwDmRjTKHRbnQzVChPQzp1M8iPzFIRz/qgD5uwT/VVX/VQD0PjnmQjX8vAF8WZb6vARcq0KFsTNChPJMfeIzp1OxtCHYuBGZQ2aqAADEIR76ugRDkv9hbcEAf/+/Pz+xMD1/AAD7vAPTNDQAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAApORoBAAAAYHRSTlNXoAvWbQYkGfQCmBAbBBD4AwH/AVqG+Io2BQOf0wEFAXJaAwD+/v7+/gH+/jw8/gMDAgJ2dv7+c9b+qQECGf5Ew8P+NwM5AwMMORD8tPz9uP64/v79A7ZH//8CBP0C1wl+nCIBAAADXElEQVR42u3ZCVPaQBQH8ID32fu++8KSBaX1aEMTQECNiAoF61Gt+v2/Rd/mIAnZ3DjT6eTNxBkT58ebP7vJbhTgnkrI4AzO4EgwpWkxVfXCppocN1FVpU5Y92Z38/jzLJm7h0d3f5lZqg0jK+SmJEk6F/JwlqBp9SF0p4+LxeLt4gX+ZsEU8rkKloTHFJ64ievWAC5uy+VysYjHYleXBZZD/rwimVWRhGuI2bOK7RZRNap83GV5Mxhsl9G52VjfIa1B93jE6jLoMAVBchWLI7qM3WEMRWeVL/C7FODmztWwEccT0KK5GjyaLrtdbPl9DQQKu5KnvilzkI/i5qGe+z7mYi2DKpzBbsULi9UdFl7YaKCwUxW9cHkfYcqHRVEGOAh28bIsij+48J4/LCr1wO8Qr9UVMQnM4vAf0ngBY0gGYxwdP5lCRzb+JhEsKh1+0AfQUcQ0MIujRjmTzYghDK74w/ro6Ljdjj4awuFZNtf8YTY6NEfTVDNGQxj8Gl4eSY1KAKyPjprjFmnH4AP31uCL8BXWL+f/NNxxuGE9jtrIld3XPPDpScmEC+2fvxquOMZha7JYkyIIHhIygrGOKs44PLB+78Aai4ED94gbbv9+7IjDC2MceCPVZO95F3x6QsZgdxw8GOPwxDAODwnxwIV2246DC4vVqhgM9wgPZnFYo4MP82sEGzHwYDuOJPCQEF+40DZHRwK4R4JgM474sB2DH2zEERceEhIKszgaMeEHJAqM9PxUDFh8+5xEhAuXL3LR3dyzUmS48BHkqK4MWzHgbYDDahS2egg0HvwK5pRwV5mBlZgdb+AqWQ6PAbTNuDBwb77jMVCIDwM9gHpAHLjkYE/vBDB7wPnHIZvLr0Qw2+bw48AYZowlQTKY+/Q0nq3WfjAhDPAZvJNFdqwzEsOsafdkMUZDephtYJxxvLmDa8fFNLC5JxjF4FrYpoLtdSvGoLlXtelga7Jw1uEpYX02yBjDDEwaNuaZd0eSHsaga5ydzgRgfmVwBv8L8MY9wGQNFgTYWO1PGC4NllbwLRav5ZQdr+FZfKF3BevNsdVmGrjUYq7+bvMdrG73m/2mVf3mU/y0yPCn1qBl1aA12FqCD9bb2MjtRasF+/3x1QTpzc3svwoZnMH/H/wXOvd7vRXOWzsAAAAASUVORK5CYII=", label: "Gmail · 寄出整理稿", pos: "b", h: 61, constraint: "on" }
  subgraph TOOLS["n8n 執行工具"]
    TIMER@{ img: "data:image/png;base64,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", label: "每分鐘掃描", pos: "b", h: 39, constraint: "on" }
    LOCK@{ img: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAFgAAABYCAMAAABGS8AGAAABgFBMVEUAAADv1ZglNz0oO0AcMDkAVVUuPD0kNz0lNz0lNz1malt5eWO4qoAlNz0mNz2Lh2sXLDcmNjwAf39VVVXEs4X+4p9yUDBtTjBJVE4AAH8sLEoqOEQkOEA2REVFQjgAPz8nOEEmOUBbYVZucV4mOUA/QTmwo3yimXbiy5ImOEAZTDMAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABc7oDjAAAAYHRSTlMA//v+/AMMRsqv////imv//jACA///////AgkXV///BC3a//92/////4MKAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAADWcGQrAAACxElEQVR42u2Zi3KrIBCGFRDQBFBrEk/MPentvP8Dnl3SyXSmVQF1TjvjP520Ffy6sruwbqNo1qwfp4Rz/MZ5Mi629ZfBOgn9rtS7FqcxreW3lNAPkfTGR7KaK6AS0ONT8zG4QgIPvmQKkvZHKsVQahlpIMHza74FM+FDp/aChqFBXIUGpsXni0WK19QQcoJcSuC5kwelBL8JNFqFexDXgZBz8TWOizMMDFiNE7qq+G6kQB+GhnTJYTGpiI5fh46RgKE0zOQnWEpcyW9jlluvCpgUoC0YLP+2po0Ek7cB2D+wjoTqNtcnkQaTC5jmL7yzabuzjBr7d0MEKZbystO1aRBYokWt2w3HJ5Ih3AZCddfu9qdoBxOaAHBhkzlpT3fRlj092wQERR8YwyLxBu9cwLsAsHABixn8c8FJh8LAx48w7cwgBB99S7UG41iLDuGBuGv8ijl+k8RR8uZRFmlJ7+VUv2CidN6VFVDz/FEGduk+T7mdoXhMssy8LB30YjJmj1yHUxUOdrJ/jVexk1bx655gkdBfTEBxSStHrEVXcIPkpUMxwUzsJcP6SwxbiOxjT+1bC5vPZzNlF1/whdHe8zoB8MIXvABwX/qB74LAkoeDV3FbDA4DVybLTDU+2NAcRM3YYHPfO0huxgVjdpHDAV9qqjHBK5NTslmvN4TmZjWmxVlOD+vNZn2g+TX+DeDplsI67/l5dOfZcLMaO9wwQezZaSZI6ZqQuppiE8oYy+IZPC2YkGnAJs/NJOA3Y94mAQ87TLGuuPqCrw51BVZCtS+4Jr2VrG0WkMqPW5HOBsSjYUOZp8k1o/1NHNsc9HPfgrm1DbFAZvXSFbusGXGICayQsQPCyP6SOeiyh6m4EE4NuELiOxNzEr43Sec+y1afqbPOeuvey4u4UCp1kFKCRx5dPa+WpV9/k5euLdv5n0+z/r/+AWyrMPUEfbB3AAAAAElFTkSuQmCC", label: "處理鎖", pos: "b", h: 39, constraint: "on" }
    FF@{ img: "data:image/png;base64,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", label: "FFmpeg", pos: "b", h: 39, constraint: "on" }
  end
  style TOOLS fill:#e1eedf,stroke:#9ebe91,color:#344f47
  REC -->|"錄製並轉封裝 M4A"| INBOX
  INBOX -->|"讀取新音檔"| FLOW
  TOOLS -.-> FLOW
  FLOW -->|"分段 WAV"| ASR
  ASR -->|"合併逐字稿"| RAW
  RAW -->|"依模式產生摘要"| GEN
  GEN -->|"Markdown"| VAULT
  VAULT -->|"轉成 HTML"| MAIL
```

</details>

寄送整理稿後，流程會清除暫存切片與處理旗標。旗標逾時為 180 分鐘。

## 技術棧

| 元件 | 用途 |
|------|------|
| n8n（自建 Image，含 FFmpeg 7.0.2） | 自動化流程引擎 |
| fedirz/faster-whisper-server:latest-cuda | 本地 GPU ASR 服務 |
| Systran/faster-whisper-large-v3 | ASR 模型 |
| Gemini 2.5 Flash | 筆記與測驗題生成 |
| Obsidian（本地 Vault） | 筆記儲存 |
| Gmail（n8n OAuth2） | 筆記寄送 |
| Syncthing | 跨裝置音檔同步 |
| Docker + Docker Compose + WSL2 | 容器化部署 |
| Python 3（tkinter + ffmpeg dshow） | 錄音前端 |

## 環境需求

- Windows 10/11 + WSL2（Ubuntu）
- Docker Desktop，需啟用 WSL2 Integration
- NVIDIA Driver 580.88+
- NVIDIA GPU，支援 CUDA（開發環境：RTX 4060 8GB）
- RAM 16GB 以上
- 磁碟空間：模型快取約 3GB

## 快速開始

```bash
# 1. Clone 專案
git clone <repo-url>
cd lecture-autopilot

# 2. 建立必要目錄
mkdir -p n8n_data audio_input whisper_models

# 3. 複製並修改設定
cp docker-compose.example.yml docker-compose.yml
# 編輯 docker-compose.yml，修改 Obsidian Vault 路徑

# 4. 建置並啟動（首次會下載 FFmpeg 靜態檔，約需 1-2 分鐘）
docker compose up -d --build

# 5. 確認容器狀態
docker compose ps

# 6. 預載 Whisper 模型（首次必做，避免第一次呼叫 timeout）
# 瀏覽器開啟 http://localhost:9000/docs
# 執行 POST /api/ps/Systran%2Ffaster-whisper-large-v3
# 回傳 409 "Model already loaded" 表示成功

# 7. 開啟 n8n
# 瀏覽器開啟 http://localhost:5678
# 匯入 workflow.json，並連結 Gmail 和 Gemini credentials
```

## 設定說明

### docker-compose.yml

將 `YOUR_OBSIDIAN_VAULT_PATH` 替換為本機 Obsidian Vault 的實際路徑：

```yaml
volumes:
  - "YOUR_OBSIDIAN_VAULT_PATH:/data/obsidian_vault"
```

其餘設定通常不需要修改。各環境變數說明：

| 參數 | 說明 | 建議值 |
|------|------|--------|
| `user: "root"` | 穿透 WSL2 掛載 Windows 磁碟的 ACL 權限限制 | `"root"` |
| `N8N_USER_FOLDER` | 切換 root 後必須明確指回資料目錄，否則 Workflow 消失 | `/home/node` |
| `NODES_EXCLUDE` | 顯示 Execute Command 等預設隱藏節點 | `[]` |
| `N8N_RESTRICT_FILE_ACCESS_TO` | n8n 可存取的路徑白名單 | `/root/.n8n-files` |
| `N8N_GRACEFUL_SHUTDOWN_TIMEOUT` | 確保 SQLite WAL 有時間 checkpoint，避免重啟資料遺失 | `30`（秒） |

### recorder.py

開啟檔案，修改頂部的以下變數：

```python
# 取得裝置名稱：在 CMD 執行以下指令，查看輸出中 (audio) 旁邊的名稱
# ffmpeg -list_devices true -f dshow -i dummy > devices.txt 2>&1
MIC_DEVICE = "YOUR_MIC_DEVICE_NAME"
SYSTEM_DEVICE = "YOUR_SYSTEM_AUDIO_DEVICE_NAME"

# 音檔儲存路徑
base_save_path = r"C:\YOUR_PATH\audio_input"

# Obsidian Vault 路徑（新增課程類別時自動建立資料夾用）
# 在 add_category 函式中修改
obsidian_vault_path = r"C:\YOUR_OBSIDIAN_VAULT"
```

### n8n Workflow 匯入後的設定

匯入 `workflow.json` 後，需要手動處理以下事項：

1. **連結 Gmail credentials**：找到所有 Gmail 節點，連結你的 Gmail OAuth2 帳號。
2. **連結 Gemini credentials**：找到所有 Gemini 節點，填入 Google PaLM API Key。
3. **修改收件人信箱**：所有 Gmail 節點的 `sendTo` 欄位改為你的信箱。
4. **啟用 Workflow**：右上角切換為 Active。

## 核心機制說明

### 防重複處理旗標

系統用 `/root/.n8n-files/.processing` 作為處理鎖，避免同一音檔被重複觸發。旗標有 180 分鐘自動超時，防止流程中斷後永久卡住。

手動清除：

```bash
# Windows（雙擊 clear_flag.bat）
# 或在 WSL 中執行：
docker exec n8n_core rm -f /root/.n8n-files/.processing
```

### 為什麼用 MKV 錄音

m4a 的索引表（moov atom）寫在檔案結尾，ffmpeg 中途被中斷就沒機會寫入，整個檔案損壞無法修復（錯誤碼 `0xC00D3707`）。MKV 是串流寫入格式，中途斷電最多只損失最後幾秒。錄音結束後再用 `-c copy` 轉封裝為 m4a，純封裝不重新編碼，三小時的檔案約 10-30 秒完成。

### Whisper 幻覺抑制

靜音或環境雜音片段可能讓 Whisper 進入重複迴圈，輸出大量無意義文字。雙層防禦：

**API 參數：**
```
vad_filter=true
condition_on_previous_text=false
temperature=0
compression_ratio_threshold=2.4
```

**JavaScript 後處理：**
```javascript
function cleanHallucinations(text) {
  let cleaned = text.replace(/(.{2,10}?)\1{3,}/g, '$1');
  cleaned = cleaned.replace(/(.)\\1{5,}/g, '$1');
  return cleaned.trim();
}
```

### 為什麼不用 Local File Trigger

WSL2 的 Docker Volume 在 Windows 端寫入檔案時，不會觸發 Linux 的 inotify 事件，所以 n8n 的 Local File Trigger 節點完全失效。改用 Schedule Trigger 每分鐘執行 `find` 指令掃描，沒有任何依賴，完全可靠。

## 啟動腳本

每次重開機後執行 `start_automation.bat`，會自動：

1. 確認 Docker Desktop 是否執行，若沒有則啟動。
2. 在正確的專案目錄下執行 `docker compose up -d`。
3. 輪詢確認 n8n 是否就緒。
4. 自動開啟瀏覽器到 `http://localhost:5678`。

> **注意**：啟動腳本必須先 `cd` 到專案目錄再執行 `docker compose`。若直接在其他目錄執行，Docker 會掛載到錯誤路徑，建立新的空資料庫，導致所有 Workflow 消失。

## 檔案結構

```
lecture-autopilot/
├── Dockerfile                  # 自建 n8n 映像，內含靜態 FFmpeg
├── docker-compose.yml          # 服務編排（需修改 Obsidian 路徑）
├── docker-compose.example.yml  # 範本
├── recorder.py                 # Windows 錄音前端（需修改裝置名稱）
├── workflow.json               # n8n Workflow 匯出檔
├── start_automation.bat        # 一鍵啟動腳本
├── start_automation.sh         # 啟動邏輯（被 bat 呼叫）
├── clear_flag.bat              # 手動清除 .processing 旗標
├── categories.txt.example      # 課程類別範本
├── .gitignore
└── README.md
```

目錄（不進版本控制）：

```
├── n8n_data/                   # n8n 資料庫與設定
├── audio_input/                # 音檔輸入目錄
├── whisper_models/             # Whisper 模型快取
└── backups/                    # SQLite 自動備份
```

## Troubleshooting

**Whisper API 回傳 500**

模型尚未預載，或傳入完全靜音片段。先透過 Swagger UI 執行 `POST /api/ps/Systran%2Ffaster-whisper-large-v3` 預載模型。靜音片段 crash 是正常行為，在 n8n Whisper 節點 Settings → On Error 改為 **Continue (using error output)** 即可跳過。

**ASR 輸出大量重複文字**

`compression_ratio_threshold` 設定過低（不能是 `1.0`，應為 `2.4`），或 n8n 內部 Binary 欄位名稱不固定。在 Code 節點加入：
```javascript
binary: { data: Object.values(item.binary)[0] }
```

**find 偵測不到 Syncthing 同步的檔案**

Syncthing 保留原始修改時間，新同步的檔案時間戳可能比參考點更舊。改用 `-mmin` 而非 `-newer`：
```bash
find /root/.n8n-files -name "*.wav" -not -path "*/temp_chunks/*" -mmin -2 | head -1
```

**重開機後 Workflow 全部消失**

確認 `docker-compose.yml` 有 `N8N_USER_FOLDER=/home/node`，且啟動腳本有先 `cd` 到專案目錄。對比容器內的 `database.sqlite` 大小，幾百 MB 才是正確掛載，幾百 KB 表示建了新的空資料庫。

**Whisper 容器 CUDA 錯誤**

WSL2 重啟後 GPU context 需要完整重開機（不是休眠後喚醒）才能恢復。重開後在 Docker Desktop 重新確認 WSL Integration 設定。

**麥克風有訊號但錄音靜音**

多半是筆電的硬體隱私快捷鍵（Fn + 麥克風鍵）被誤觸，在系統層級切斷麥克風輸入。重新按一次快捷鍵解除。

## 已知限制

- 靜音或強雜音片段仍可能有殘餘幻覺，即使雙層過濾後。
- Schedule Trigger 每分鐘掃描一次，最長有 60 秒等待才開始處理。
- Gemini 節點重試間隔最短 5 秒（受 n8n 實例限制，建議值 60 秒無法設定）。
- 會議模式無講者識別（Speaker Diarization）。
- 強依賴 NVIDIA GPU，無 GPU 環境無法使用。

## 授權

Apache-2.0 license — 詳見 [LICENSE](LICENSE)。