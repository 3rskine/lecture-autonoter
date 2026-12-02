[English](#english) | [繁中](#繁中版)

---

<a name="english"></a>

# Lecture Audio Automation System

An automated pipeline that transcribes lecture recordings, generates structured notes and quiz questions, saves them to Obsidian, and emails the result to Gmail — without any manual steps after the recording ends.


## Motivation

There is never enough time to organize notes after class, and recorded audio sitting idle on a phone is a waste. Once a recording finishes, this system handles everything: transcription, note generation, Obsidian storage, and Gmail delivery — zero manual intervention required.

## System Architecture

```mermaid
---
config:
  theme: neutral
  flowchart:
    curve: linear
    htmlLabels: false
    nodeSpacing: 24
    rankSpacing: 40
---
flowchart TB
  subgraph INPUT["Recording and input"]
    direction LR
    RECORD@{ img: "data:image/png;base64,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", label: "Windows recorder", pos: "b", h: 32, w: 32, constraint: "on" }
    FILES@{ img: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEAAAABACAYAAACqaXHeAAAEMUlEQVR4nO2bO2wTSRjH/8uJk+44+4IwOU53OqSTQKGKSUGViI14FCAUh4ZAZYhEAYKAhERBwaOjQBAQFAgUaHg0xAiRAoqsCRQ0QCoQBRIF4i2MzUMCwfD/lt2wiWMz6zh+rPcnzc43a69n5z/fNzOaXRtocEIBmErijVJNn3PoUkCCP9IExWQgzo+mH4V7rCvDujOsOzUzgsuzDSPDT3zD6/3xKqsSX4E+miZqC2sG0B+LGina2mgL8DKnTKWwl6aJ2sYyDOyfGzEsaKAlwIusGmCWRD1h4EhzxNhJqyhFBXDifJCmifrE4vjQXWx8KCiA3fgshvmNOIv1CwfMmVF0FhKhoAB0+2FmJoKB1Rw1OpnnYTDlwcYPMEsiSBjo55iwg9Y48gRwRvthmoGDs0PnxNkhTwD2vjTeRDDJCwWDaQxnkSOjfmCZAXR7F0vjBGDvWwCWMgUWBVz+K2okaNqMCWBPezm8oRl4uDaY7U6LYwKw95MABpgagY0cC86AjAnwPKtSLHTRDDzKEwZs83foARZ8xv/QrQcYunkfdx48YWly/o5Fsaq9BetWxvHHb7/yTE2QpgeYID8EeKvushSnqUX/uRFcvD5KSw8RYk/vMrS1/MNSleHyuPlPYzEtNtmBHqCYaTFy5xF2HxuiBcybE8HqjkW0Jke84y6Ty+r2RZgXi9CaOm0t/2LBf7GSPIseYLfdPgh+BHB7Xyq+dChp58WQ754evI13Hz+xVF4Wzo9hz6blthB+mJIAWw8O2r26mO58fHc3z/ycZ69zOEURbtB7yi2EhNfZAz0/7QgvFReg3IiIVzkAizcKvYkl6O1aQkuPuhfAZe2us7Z3dbT9j4PbVvGMHoERoNR7KYsAC+fPRd/6Dp6pHv3nR/Dw8cvKCrBm5wBeZ97Tqh3mNM3ClcMbaekRCjAVAbwhsL2nnWeqx9ELNysfAq4AfiudDkq9l1CAUIBQALvt9kEIBQgFCAUIBWCmRamVTgel3ksoQChAKIDddvsghAKEAugLIBuRstUtXDux2ddubDmRjdGVW07SAtataEXfBv3dqSkJ4H0wIlvSS7khOev3yorw/sMnpHkfT19lWYK9ISobo7pMJsA9Zq1MWni9oNr47X0ySgHizMcJYKGEh6OyNy8xWA0k7nvYeD8975D/cPR5+HhcJdHIL0g0/CsyAr3Ags9xoN5QHvcXxgnQ8K/JCQH3gjRj34SHPAEa/lVZ4UVOHWGw9NEMDrovS7sELBTyXN+loADOtGjBx/K4RhnltGe6095ECgogOCKkaNarJ6TZ+EShxgtFBXCpyzGhQMxPREsAwZkd9qH2vSHN0X7fxNG+ENoCuMhi6QuQ5IVdLNYMiiu8X4Az3kWODmxHaTjjQ4IVJ/gjTTwlqZWpEshGRIZ1Z1i3/HU2VSzOi8HrG5uGF+AbnlWmX8ohziQAAAAASUVORK5CYII=", label: "Audio inbox", pos: "b", h: 32, w: 32, constraint: "on" }
    RECORD -->|Remux MKV to M4A| FILES
  end
  subgraph LOCAL["Local processing · Docker / WSL2"]
    direction LR
    N8N@{ img: "data:image/png;base64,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", label: "n8n schedule and lock", pos: "b", h: 32, w: 32, constraint: "on" }
    FFMPEG@{ img: "data:image/png;base64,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", label: "FFmpeg WAV chunks", pos: "b", h: 32, w: 32, constraint: "on" }
    WHISPER@{ img: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEAAAABACAYAAACqaXHeAAAGS0lEQVR4nO2bXWxTZRjHn9PS4YDNfYARlhiMIyZiZCSgV7JOUSKaUC4gIZI4uDFhF6gIJnLBiMFEEAMXM/GGzQRDhAu6RDEYcQWvBBKGERNlRmMCGPfpBpu0tMf//3Snfbudjp6Psq7rLzntc5716/2/z/O8z/mYJrOckgDYHKEP6lUj8dgG8ekhSWhVuiZV+LAG/Cnv6CLdmi5D+O4hfHe4wh/o1Kq1IfzJNvjN9hgevBeSeGIn3hmUQkKXiPh9Ryur54SxlzM5CzAyGAvqcX0f3hGUQgZCaH5tf0V1ICI5kJMAw/3Rdjw1ywwCAztSUVv2NswpweuyM57np/GqoMxEEA2oDxunqg9ZBeDghxOxLrygAbszFh0Fs9IXaMomAsZnzXBftAt/DUoxgEioXFjWBGsSGrZJzMScvx8Y6FHUhLdgZgB/Jka1T+hdMIsOzac1TVwdJglQVKE/EYtU0LClMJqcROI0zOLF59uoNkuZAvRFI/A0wixedL2zcuHcECyDlABc9kYSsUGYnvLfaFQuRa7L4qU1Uv/UYnjSXD7fg0eRVY31eEzT88stufXngKwOLpOH5pXB4y0VvkC1uSymBMDsN2OvHaanXPj6moQ7fpTy+WVyoGMrPEluYICHd4dhiew6FJI6CGSyt/m4jN2JSqj5OVnz6nJ4PEaXbagFHQIUAe6GRdM2wPSUsyevyNlTV2CJfHJqOx6TcJY/3fcNLJEd+1/JiI53Nh3Do8i6TStl3eaVsDxGSQNFgGgEe40wHcNBfXuyG7Pbb8yglzCC6pbWysubGzLEcoQu5xEBQQEpAf7tj17BTgNMR6gznW/cRoaO9vjh2jLjAzDmJOj+4HcGZ94MZxatZ5uWSTmeSSwWNyKisqpcahZVwJOGfsKZVRnoHZHhoTHDHwj44UlyMfKbDPbegTU5bexSWVtmjN14IG4EaGs9I79f+9sYfMv+9fjh6YLmJVxRDr172hDhieWPSkvrenid4akAZtVmxWblzidcUbiysCaoq4pdPBXAqmozLTrxY2/8MYA959Q8skC27V6biiq11qiril3yLsDhPWHXgzepe7xGdh0MwSogAZiP7PBGEfr8UeSF0DPy2uurYKVFYa46LVaMItYWYg72qy8uy/fhn2BBcIg9D6ngpGN0LQDzkPmo8mRDnby5dx2stABqVNiFwk6c7c8OnJVfu2/ASsO6w/pjB9cCcHaOfXTOiAST1cF62dKyBlb+BDjRdgGR1wMrCWd++3sv2o4y1wKoWA3WymcXKwGsfE4oCVASwAMBeEjLGtC27wz2Mgf7IARg18kaYPYIdnAtAJfAE20/wErz9OrHZPuetbDyJ8Cxg9/Jz5f+gpVmS8vzKMDLYOVOSQC3AhCmwNjo3dSRoDrYfAmg+nhEWD5v7vSkgIrVYK18dlEHayWA6XNCSYCSAC4FYCvcfvCccR7AZDpaYZ4X2LZnGlrhWX8wxAboYtd1IwLMH2l1OFy/fLFxSOwEHgr3XLsFKy1AxuEwxGUE8BwkGyI7uBZAxRwsf5A52x/s+NI4d+cFXOZ48YRYRYUT8i4Aa0RnO06JoVdwQ/Wi+WiuXjJEIAUpwPtvHDdSgnnIfMwnrDusPwz5Dz/fCo8zPBXAPC3OfNyBU9XmbHkNRf4Y1xMH/rlt1JWCOS3OcDfbYYrAvpzP5F4sgTRIXhipXrQAnjQ34SdLcAFEZbD3durCyJyAD54kPP7g4AnbYLtLn4qVAN14WoHNEWpu5hu11jjkKgRowLMigEcXRykET4czXL2EOc/T4xy4m5k3sLo4Wro83hdtxl47TE9hxWbl5gyqVZvLY7YbJMxVhSsKVxbPsbpBIp+3yLBjXILwVWeZsKgRFk0VRsdNpJGTDi8XLG+RIYiCCDyNMIsXJfxJpgCz/TY5UtRRoFR/k0kCzPpbZclIf/SILrITZtGAgeZ2s7RJUaWCReibZBVgfFmMiIv2uEC4imUvaC57E8kqADFEiMfQIc7QSMDMV/gDoWyDJ1MKYDITawIGZpnzE8HrcsNYHeJ6K97RiN3CBbOu+bXWidU+GzkLYGI0S/F4cz4OnFyBDk/8/g61yckF2wKYjNeHECxsWhU+qQruFdgeBFcx00P4bmwa/3U2PFWeT4VjAYqFWS/A/6tR+261mNSCAAAAAElFTkSuQmCC", label: "Whisper · local GPU", pos: "b", h: 32, w: 32, constraint: "on" }
    TRANSCRIPT["Merge transcript"]
    N8N -->|If unlocked| FFMPEG -->|Transcribe chunks| WHISPER -->|Clean and accumulate| TRANSCRIPT
  end
  subgraph DELIVERY["Generation and delivery"]
    direction LR
    RAW@{ img: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEAAAABACAYAAACqaXHeAAAEzklEQVR4nO2bTWwUZRzGn8Gg0dC1xLVKTDQx0eCJhQMHFdxG5EAP3Xoh0UtJjQcFwRNNxIixieXWCnowNuWiCRfYHsoBMZ2KeuCA7UmCiYkmpgprWHeJRo2OzzPMLLOfzOzS7XzsL5md/7vb+Xif9//xzkcNJJyeAFza4rpl9f9TxrAF5LiTflhcDGT40+pjYYnHKvLYRR47v74PcxsNo8hfAsPtg1EoWbn/gIM0swgX5jpgOp0y8rR941uAa2Ura1l4h2YW4cY0DLz7YJ9hwge+BLhasma5GkWUMDA10Ge8SaslLQVw4vwMzSyiicn8MNIqPzQVwO58CQv8iwyb0YUJc30Kg81EaCoA3X6BqyzigTmQMga5rsPgUgc7P8vVKOKEgWnmhEO0qqgTwMn2CzRjB6vDYG11qBOAo6/OZxFP6kLB4FLBmeQo68eWdcCId7JUJQBH3wTwHJfYYgFzD6WMHE2bigB22SvjOs3Yw7nBRrcsVgTg6I8CmOWSBPYxF5wEqQjwa8nKszFMM/ZYnjBgn29CDzAR8/j3sEgPyILcEuB361u2MjQDcePPv3Hq3BK+/6mAG3/8xW9Wnw333YMnHk1j7+4MNtx7N78JCKfHA/cbW2mxyw70AIurQKjT48fPYqVQYqv7bEqnMHlgjy1GUOgBdt/tDxFUAI38/mOnceXHAluwT0Ij0w1WrpXwy29lWsCTj6Vx4vCLgT2hYwEuXf6ZApyhxdtDL+3A3he20Ooepz5fxvRnF2iBAoxg2+ZHaPmnYwFm5i5iJn+RFvDN7H5+dhd54O7XPqYFjOW2Y2x4Oy3/rIoAOqmJT87b4RD0hG6Hjqecc+SVXRV3f3rfCX6GSADvdzu3PV51su0iUcc/mLdDTng7GzoBdLKvT562R0p0kqWF9uOtMtrPh+O3El7oBBAS4T2GwYVLP7AF9LEyKEnueWYzW/45+/VlO5xctP2hl3dWOi9CKYCLN0uLoWefwltjz9NqjQTUdvNffcfWTSRgoyoTagGE4lbxq04J1ezJA0N4+IE+tupRbR8/Pl+ZW2i05fJy/UaEXgChznvzgkLifeaF2rqtkJmY+QJlZzq9lb8fe2PIFqEZkRDARW6tsHDxnrR3X0LuLre/HZESQCixTX36pe0VQqVSF1AKFaHRfpulcwe/90PkBBAKhYmZ8/bai+L8yNgue+2XSAog5AHeUtmoxPkhsgK4KCSEBGiHyAvQKT0BegL0BOBnT4CeAGsuwLmPXg1cwztFc4k1vSWm6Wuib4pqBLxXebr7synd+DL3TrNSKHNpfJfILx0LINT5w7ze13X8WqD7CrpklghBaSTAEleB/VieoEdjVyiGruy6gR7AyOV1lynoyDssU4AM11UCmEjyw9He4/GkvyCR+FdkBL3ARMzzgOVxf1ElQOJfkxMx94JFxn4WHuoESPyrsuJq2ZpisBykGR/8viztErNQqHN9l6YCOGXRRBvT45CxzLKXdcteLU0FEI4IeZpR9YRFdj7XrPOipQAukcwJTWK+Fl8CCKc6HEX4vWGR2f5obbZvhm8BXDRZ+hcY5YbDbIYGizO8u4CT3kmOH9iP9nDyQ44HznEn/fxKyxYu3UDP2Ys8dpHH1r/O5lvFeSu4fbJJvAD/A9DMBm6KpX5vAAAAAElFTkSuQmCC", label: "Gmail · transcript", pos: "b", h: 32, w: 32, constraint: "on" }
    GEMINI@{ img: "data:image/png;base64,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", label: "Gemini · notes", pos: "b", h: 32, w: 32, constraint: "on" }
    VAULT@{ img: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEAAAABACAYAAACqaXHeAAAFaElEQVR4nO2bX2gcVRTGz7xUbDcxNam0tKlQscUH6RTBQjHpBKOIUrON2hbxIc2TiE0qFKEKWn1QkD4kqYpPTR5E2qpxY1VEIk4SKVSQbPBBGrFgt6HFJLZmk4p9Wb9vdmf/zu7emXU32c384Mw9M9u5c893752ZnjvRZJXjCwDzRCx2o0GWljrgBLHbkDAdVgnCsJuWaVpI1q0b0bT13HeNawFiC1eCuGgvXENWFiY6o1+r3xqCr4yyALFoxBCRN2GGrGxMEXlLq2s2RQENVhT0+iB6vUuqilifVrf1FTgFKSiANc8XF7+Aa0h1YkogsL/Q/SGvAIngf4Crw6qZMERoyydCfgGiEQZvSG1g4p7QhjIHDZZDdc75ovRDhKMoM8gRAD1viAh7vxZpgwimpKHBMoAADN6Q2iRnKmiwJBj6fMnhXb92icX2p78sZQoQjZgishdWy4xgFARRWiQFSDz2bsCtfQKB9fZjMSXA4tUuqDAIV5mZ6TC2KTZv17EtPyVfV9MOa4EtQwJSAkQjIRQdsKLc/mdRhk/2yGxkGnu5bGjeLmvWBmTLjl1oHE3HUfcw0JnpSbl6aVJu31oseL3OYwOy5s4A9pRIToN0AUxRnP+jQ+/Irxe+gafGHRBjm94q+qPPSVPz/TiSn7nIbxL+/lO5HB6XfxG0Kg/seVLau16Dp8QYBDAEpAswiUKHFWX45BFhzzCY1oM9sjB/XRbmruGXODPoMR6LzqeO2VCI1kM9Unf3RuyliP51XcbPDFiBZ1PXuEnqGzfKZowom/qm+LHxswOWaBxpncdO4RclwhDAqixdgBgKJWwBil2UDePw5b+9HJ7AkTgcEU+99K51PuHvX394PKPHt+kt1u+cRhQ6H6ptyQYCWLFbG1IOAdJhD3/1wXFLFBuKQBi8Det8rPv1nBGSDy9tIRUXwObi+dPyE4xwJBC751sO9IjefgCeOl7bsmwCkHQRbB7e1y27YW7x2pZlFYCP0U/ePpy8SfIm9/wbg+LiMZbEa1uWVQByYfgj+fnbj+GJPPTEC7Kn80V47vHalmUXgOezHsI6WJcXWAfr4vmsRxVfAF8AXwArdmtDfAF8AXwBfAFQKOH1ounwfNZDWAfr8gLrYF08n/Wo4gvgC+ALYMVubYgvgC+AL4BrAZiPb0FWmLjN/fN81kPYcAbgBq4ZkAlkhblewPNZjyolCVBsXYC5viaIw4zuBmR0KU52tqeYAMwaMchZJFGZWZ5DkHbu0AmX6wKlCcDM7udoPBupSj3SXruf7rbS3RTDSQDWx/T5xS9PY10hni5TgfU9gzoKpc+zKUkAGwZhw16yiWJRhD1HobLh6NDbD8o99+6Q86dexRGRfUfekz//uCTh0bOOvczAOJLqsBBiw9Flw98oghv+FwFUoEizV+LLXXYSlKy9q1Fu/T0PL9MnTJJytHDlhyOjHDgJwLvKTljZoBgc3iydYLAMnGWZmYIAOsoMAUxRXBwtlfDoOZk4NwAvhZdFkRJwXBwNoeiAVYTJ787Ij5+9D0/kkWdfll2PH4JXMUYgQBBlmgAePpAolWu//4KtyKb7HsS2gjh+ILHaP5EhmAamVOg+sIwkhz/JFGC1fyZHanwUJO/+Nk4CGLKaP5UlEKEPRS+sluhH8EdRZuAoAIEIptTOVBhD8IY4kF+A+GPRlDK/HleAKTz2DPuxl01eAUhChBDcvbBqZAzBB/MFTwoKYIPp0IeiF1ZNOM75bJQEIBDBEJETsvJHwxjsBII3RQEN5orEy1KXVPA/ToqMYM4Opb/kqOBaABvr/rC0FIQTxG5DwnbCKsEU7KZl8T+dDRWa54XwLECtsOoF+A+63L9ufEDLgAAAAABJRU5ErkJggg==", label: "Obsidian vault", pos: "b", h: 32, w: 32, constraint: "on" }
    EMAIL@{ img: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEAAAABACAYAAACqaXHeAAAEzklEQVR4nO2bTWwUZRzGn8Gg0dC1xLVKTDQx0eCJhQMHFdxG5EAP3Xoh0UtJjQcFwRNNxIixieXWCnowNuWiCRfYHsoBMZ2KeuCA7UmCiYkmpgprWHeJRo2OzzPMLLOfzOzS7XzsL5md/7vb+Xif9//xzkcNJJyeAFza4rpl9f9TxrAF5LiTflhcDGT40+pjYYnHKvLYRR47v74PcxsNo8hfAsPtg1EoWbn/gIM0swgX5jpgOp0y8rR941uAa2Ura1l4h2YW4cY0DLz7YJ9hwge+BLhasma5GkWUMDA10Ge8SaslLQVw4vwMzSyiicn8MNIqPzQVwO58CQv8iwyb0YUJc30Kg81EaCoA3X6BqyzigTmQMga5rsPgUgc7P8vVKOKEgWnmhEO0qqgTwMn2CzRjB6vDYG11qBOAo6/OZxFP6kLB4FLBmeQo68eWdcCId7JUJQBH3wTwHJfYYgFzD6WMHE2bigB22SvjOs3Yw7nBRrcsVgTg6I8CmOWSBPYxF5wEqQjwa8nKszFMM/ZYnjBgn29CDzAR8/j3sEgPyILcEuB361u2MjQDcePPv3Hq3BK+/6mAG3/8xW9Wnw333YMnHk1j7+4MNtx7N78JCKfHA/cbW2mxyw70AIurQKjT48fPYqVQYqv7bEqnMHlgjy1GUOgBdt/tDxFUAI38/mOnceXHAluwT0Ij0w1WrpXwy29lWsCTj6Vx4vCLgT2hYwEuXf6ZApyhxdtDL+3A3he20Ooepz5fxvRnF2iBAoxg2+ZHaPmnYwFm5i5iJn+RFvDN7H5+dhd54O7XPqYFjOW2Y2x4Oy3/rIoAOqmJT87b4RD0hG6Hjqecc+SVXRV3f3rfCX6GSADvdzu3PV51su0iUcc/mLdDTng7GzoBdLKvT562R0p0kqWF9uOtMtrPh+O3El7oBBAS4T2GwYVLP7AF9LEyKEnueWYzW/45+/VlO5xctP2hl3dWOi9CKYCLN0uLoWefwltjz9NqjQTUdvNffcfWTSRgoyoTagGE4lbxq04J1ezJA0N4+IE+tupRbR8/Pl+ZW2i05fJy/UaEXgChznvzgkLifeaF2rqtkJmY+QJlZzq9lb8fe2PIFqEZkRDARW6tsHDxnrR3X0LuLre/HZESQCixTX36pe0VQqVSF1AKFaHRfpulcwe/90PkBBAKhYmZ8/bai+L8yNgue+2XSAog5AHeUtmoxPkhsgK4KCSEBGiHyAvQKT0BegL0BOBnT4CeAGsuwLmPXg1cwztFc4k1vSWm6Wuib4pqBLxXebr7synd+DL3TrNSKHNpfJfILx0LINT5w7ze13X8WqD7CrpklghBaSTAEleB/VieoEdjVyiGruy6gR7AyOV1lynoyDssU4AM11UCmEjyw9He4/GkvyCR+FdkBL3ARMzzgOVxf1ElQOJfkxMx94JFxn4WHuoESPyrsuJq2ZpisBykGR/8viztErNQqHN9l6YCOGXRRBvT45CxzLKXdcteLU0FEI4IeZpR9YRFdj7XrPOipQAukcwJTWK+Fl8CCKc6HEX4vWGR2f5obbZvhm8BXDRZ+hcY5YbDbIYGizO8u4CT3kmOH9iP9nDyQ44HznEn/fxKyxYu3UDP2Ys8dpHH1r/O5lvFeSu4fbJJvAD/A9DMBm6KpX5vAAAAAElFTkSuQmCC", label: "Gmail · notes", pos: "b", h: 32, w: 32, constraint: "on" }
    RAW --> GEMINI -->|Notes or minutes| VAULT -->|Convert to HTML| EMAIL
  end
  INPUT -->|Local write or Syncthing| LOCAL
  LOCAL -->|Transcript| DELIVERY
  style INPUT fill:#eef5ff,stroke:#a7bfe4,color:#243b57
  style LOCAL fill:#ecf6ef,stroke:#9bbba8,color:#243b57
  style DELIVERY fill:#fff4e8,stroke:#d8bda0,color:#243b57
  %% Ionicons · 內嵌 PNG 讓 GitHub 的 Mermaid 檢視器載入圖示。
```

Diagram icons · [Ionicons](https://ionic.io/ionicons) ([MIT license](docs/IONICONS-LICENSE.txt)).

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

```mermaid
---
config:
  theme: neutral
  flowchart:
    curve: linear
    htmlLabels: false
    nodeSpacing: 24
    rankSpacing: 40
---
flowchart TB
  subgraph INPUT["錄音與輸入"]
    direction LR
    RECORD@{ img: "data:image/png;base64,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", label: "Windows 錄音", pos: "b", h: 32, w: 32, constraint: "on" }
    FILES@{ img: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEAAAABACAYAAACqaXHeAAAEMUlEQVR4nO2bO2wTSRjH/8uJk+44+4IwOU53OqSTQKGKSUGViI14FCAUh4ZAZYhEAYKAhERBwaOjQBAQFAgUaHg0xAiRAoqsCRQ0QCoQBRIF4i2MzUMCwfD/lt2wiWMz6zh+rPcnzc43a69n5z/fNzOaXRtocEIBmErijVJNn3PoUkCCP9IExWQgzo+mH4V7rCvDujOsOzUzgsuzDSPDT3zD6/3xKqsSX4E+miZqC2sG0B+LGina2mgL8DKnTKWwl6aJ2sYyDOyfGzEsaKAlwIusGmCWRD1h4EhzxNhJqyhFBXDifJCmifrE4vjQXWx8KCiA3fgshvmNOIv1CwfMmVF0FhKhoAB0+2FmJoKB1Rw1OpnnYTDlwcYPMEsiSBjo55iwg9Y48gRwRvthmoGDs0PnxNkhTwD2vjTeRDDJCwWDaQxnkSOjfmCZAXR7F0vjBGDvWwCWMgUWBVz+K2okaNqMCWBPezm8oRl4uDaY7U6LYwKw95MABpgagY0cC86AjAnwPKtSLHTRDDzKEwZs83foARZ8xv/QrQcYunkfdx48YWly/o5Fsaq9BetWxvHHb7/yTE2QpgeYID8EeKvushSnqUX/uRFcvD5KSw8RYk/vMrS1/MNSleHyuPlPYzEtNtmBHqCYaTFy5xF2HxuiBcybE8HqjkW0Jke84y6Ty+r2RZgXi9CaOm0t/2LBf7GSPIseYLfdPgh+BHB7Xyq+dChp58WQ754evI13Hz+xVF4Wzo9hz6blthB+mJIAWw8O2r26mO58fHc3z/ycZ69zOEURbtB7yi2EhNfZAz0/7QgvFReg3IiIVzkAizcKvYkl6O1aQkuPuhfAZe2us7Z3dbT9j4PbVvGMHoERoNR7KYsAC+fPRd/6Dp6pHv3nR/Dw8cvKCrBm5wBeZ97Tqh3mNM3ClcMbaekRCjAVAbwhsL2nnWeqx9ELNysfAq4AfiudDkq9l1CAUIBQALvt9kEIBQgFCAUIBWCmRamVTgel3ksoQChAKIDddvsghAKEAugLIBuRstUtXDux2ddubDmRjdGVW07SAtataEXfBv3dqSkJ4H0wIlvSS7khOev3yorw/sMnpHkfT19lWYK9ISobo7pMJsA9Zq1MWni9oNr47X0ySgHizMcJYKGEh6OyNy8xWA0k7nvYeD8975D/cPR5+HhcJdHIL0g0/CsyAr3Ags9xoN5QHvcXxgnQ8K/JCQH3gjRj34SHPAEa/lVZ4UVOHWGw9NEMDrovS7sELBTyXN+loADOtGjBx/K4RhnltGe6095ECgogOCKkaNarJ6TZ+EShxgtFBXCpyzGhQMxPREsAwZkd9qH2vSHN0X7fxNG+ENoCuMhi6QuQ5IVdLNYMiiu8X4Az3kWODmxHaTjjQ4IVJ/gjTTwlqZWpEshGRIZ1Z1i3/HU2VSzOi8HrG5uGF+AbnlWmX8ohziQAAAAASUVORK5CYII=", label: "音檔資料夾", pos: "b", h: 32, w: 32, constraint: "on" }
    RECORD -->|MKV 轉封裝為 M4A| FILES
  end
  subgraph LOCAL["本機處理 · Docker / WSL2"]
    direction LR
    N8N@{ img: "data:image/png;base64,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", label: "n8n 排程與處理鎖", pos: "b", h: 32, w: 32, constraint: "on" }
    FFMPEG@{ img: "data:image/png;base64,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", label: "FFmpeg 切成 WAV", pos: "b", h: 32, w: 32, constraint: "on" }
    WHISPER@{ img: "data:image/png;base64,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", label: "Whisper · 本機 GPU", pos: "b", h: 32, w: 32, constraint: "on" }
    TRANSCRIPT["合併逐字稿"]
    N8N -->|未被鎖定| FFMPEG -->|逐段辨識| WHISPER -->|清理並累積| TRANSCRIPT
  end
  subgraph DELIVERY["生成與交付"]
    direction LR
    RAW@{ img: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEAAAABACAYAAACqaXHeAAAEzklEQVR4nO2bTWwUZRzGn8Gg0dC1xLVKTDQx0eCJhQMHFdxG5EAP3Xoh0UtJjQcFwRNNxIixieXWCnowNuWiCRfYHsoBMZ2KeuCA7UmCiYkmpgprWHeJRo2OzzPMLLOfzOzS7XzsL5md/7vb+Xif9//xzkcNJJyeAFza4rpl9f9TxrAF5LiTflhcDGT40+pjYYnHKvLYRR47v74PcxsNo8hfAsPtg1EoWbn/gIM0swgX5jpgOp0y8rR941uAa2Ura1l4h2YW4cY0DLz7YJ9hwge+BLhasma5GkWUMDA10Ge8SaslLQVw4vwMzSyiicn8MNIqPzQVwO58CQv8iwyb0YUJc30Kg81EaCoA3X6BqyzigTmQMga5rsPgUgc7P8vVKOKEgWnmhEO0qqgTwMn2CzRjB6vDYG11qBOAo6/OZxFP6kLB4FLBmeQo68eWdcCId7JUJQBH3wTwHJfYYgFzD6WMHE2bigB22SvjOs3Yw7nBRrcsVgTg6I8CmOWSBPYxF5wEqQjwa8nKszFMM/ZYnjBgn29CDzAR8/j3sEgPyILcEuB361u2MjQDcePPv3Hq3BK+/6mAG3/8xW9Wnw333YMnHk1j7+4MNtx7N78JCKfHA/cbW2mxyw70AIurQKjT48fPYqVQYqv7bEqnMHlgjy1GUOgBdt/tDxFUAI38/mOnceXHAluwT0Ij0w1WrpXwy29lWsCTj6Vx4vCLgT2hYwEuXf6ZApyhxdtDL+3A3he20Ooepz5fxvRnF2iBAoxg2+ZHaPmnYwFm5i5iJn+RFvDN7H5+dhd54O7XPqYFjOW2Y2x4Oy3/rIoAOqmJT87b4RD0hG6Hjqecc+SVXRV3f3rfCX6GSADvdzu3PV51su0iUcc/mLdDTng7GzoBdLKvT562R0p0kqWF9uOtMtrPh+O3El7oBBAS4T2GwYVLP7AF9LEyKEnueWYzW/45+/VlO5xctP2hl3dWOi9CKYCLN0uLoWefwltjz9NqjQTUdvNffcfWTSRgoyoTagGE4lbxq04J1ezJA0N4+IE+tupRbR8/Pl+ZW2i05fJy/UaEXgChznvzgkLifeaF2rqtkJmY+QJlZzq9lb8fe2PIFqEZkRDARW6tsHDxnrR3X0LuLre/HZESQCixTX36pe0VQqVSF1AKFaHRfpulcwe/90PkBBAKhYmZ8/bai+L8yNgue+2XSAog5AHeUtmoxPkhsgK4KCSEBGiHyAvQKT0BegL0BOBnT4CeAGsuwLmPXg1cwztFc4k1vSWm6Wuib4pqBLxXebr7synd+DL3TrNSKHNpfJfILx0LINT5w7ze13X8WqD7CrpklghBaSTAEleB/VieoEdjVyiGruy6gR7AyOV1lynoyDssU4AM11UCmEjyw9He4/GkvyCR+FdkBL3ARMzzgOVxf1ElQOJfkxMx94JFxn4WHuoESPyrsuJq2ZpisBykGR/8viztErNQqHN9l6YCOGXRRBvT45CxzLKXdcteLU0FEI4IeZpR9YRFdj7XrPOipQAukcwJTWK+Fl8CCKc6HEX4vWGR2f5obbZvhm8BXDRZ+hcY5YbDbIYGizO8u4CT3kmOH9iP9nDyQ44HznEn/fxKyxYu3UDP2Ys8dpHH1r/O5lvFeSu4fbJJvAD/A9DMBm6KpX5vAAAAAElFTkSuQmCC", label: "Gmail · 寄逐字稿", pos: "b", h: 32, w: 32, constraint: "on" }
    GEMINI@{ img: "data:image/png;base64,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", label: "Gemini · 生成筆記", pos: "b", h: 32, w: 32, constraint: "on" }
    VAULT@{ img: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEAAAABACAYAAACqaXHeAAAFaElEQVR4nO2bX2gcVRTGz7xUbDcxNam0tKlQscUH6RTBQjHpBKOIUrON2hbxIc2TiE0qFKEKWn1QkD4kqYpPTR5E2qpxY1VEIk4SKVSQbPBBGrFgt6HFJLZmk4p9Wb9vdmf/zu7emXU32c384Mw9M9u5c893752ZnjvRZJXjCwDzRCx2o0GWljrgBLHbkDAdVgnCsJuWaVpI1q0b0bT13HeNawFiC1eCuGgvXENWFiY6o1+r3xqCr4yyALFoxBCRN2GGrGxMEXlLq2s2RQENVhT0+iB6vUuqilifVrf1FTgFKSiANc8XF7+Aa0h1YkogsL/Q/SGvAIngf4Crw6qZMERoyydCfgGiEQZvSG1g4p7QhjIHDZZDdc75ovRDhKMoM8gRAD1viAh7vxZpgwimpKHBMoAADN6Q2iRnKmiwJBj6fMnhXb92icX2p78sZQoQjZgishdWy4xgFARRWiQFSDz2bsCtfQKB9fZjMSXA4tUuqDAIV5mZ6TC2KTZv17EtPyVfV9MOa4EtQwJSAkQjIRQdsKLc/mdRhk/2yGxkGnu5bGjeLmvWBmTLjl1oHE3HUfcw0JnpSbl6aVJu31oseL3OYwOy5s4A9pRIToN0AUxRnP+jQ+/Irxe+gafGHRBjm94q+qPPSVPz/TiSn7nIbxL+/lO5HB6XfxG0Kg/seVLau16Dp8QYBDAEpAswiUKHFWX45BFhzzCY1oM9sjB/XRbmruGXODPoMR6LzqeO2VCI1kM9Unf3RuyliP51XcbPDFiBZ1PXuEnqGzfKZowom/qm+LHxswOWaBxpncdO4RclwhDAqixdgBgKJWwBil2UDePw5b+9HJ7AkTgcEU+99K51PuHvX394PKPHt+kt1u+cRhQ6H6ptyQYCWLFbG1IOAdJhD3/1wXFLFBuKQBi8Det8rPv1nBGSDy9tIRUXwObi+dPyE4xwJBC751sO9IjefgCeOl7bsmwCkHQRbB7e1y27YW7x2pZlFYCP0U/ePpy8SfIm9/wbg+LiMZbEa1uWVQByYfgj+fnbj+GJPPTEC7Kn80V47vHalmUXgOezHsI6WJcXWAfr4vmsRxVfAF8AXwArdmtDfAF8AXwBfAFQKOH1ounwfNZDWAfr8gLrYF08n/Wo4gvgC+ALYMVubYgvgC+AL4BrAZiPb0FWmLjN/fN81kPYcAbgBq4ZkAlkhblewPNZjyolCVBsXYC5viaIw4zuBmR0KU52tqeYAMwaMchZJFGZWZ5DkHbu0AmX6wKlCcDM7udoPBupSj3SXruf7rbS3RTDSQDWx/T5xS9PY10hni5TgfU9gzoKpc+zKUkAGwZhw16yiWJRhD1HobLh6NDbD8o99+6Q86dexRGRfUfekz//uCTh0bOOvczAOJLqsBBiw9Flw98oghv+FwFUoEizV+LLXXYSlKy9q1Fu/T0PL9MnTJJytHDlhyOjHDgJwLvKTljZoBgc3iydYLAMnGWZmYIAOsoMAUxRXBwtlfDoOZk4NwAvhZdFkRJwXBwNoeiAVYTJ787Ij5+9D0/kkWdfll2PH4JXMUYgQBBlmgAePpAolWu//4KtyKb7HsS2gjh+ILHaP5EhmAamVOg+sIwkhz/JFGC1fyZHanwUJO/+Nk4CGLKaP5UlEKEPRS+sluhH8EdRZuAoAIEIptTOVBhD8IY4kF+A+GPRlDK/HleAKTz2DPuxl01eAUhChBDcvbBqZAzBB/MFTwoKYIPp0IeiF1ZNOM75bJQEIBDBEJETsvJHwxjsBII3RQEN5orEy1KXVPA/ToqMYM4Opb/kqOBaABvr/rC0FIQTxG5DwnbCKsEU7KZl8T+dDRWa54XwLECtsOoF+A+63L9ufEDLgAAAAABJRU5ErkJggg==", label: "Obsidian Vault", pos: "b", h: 32, w: 32, constraint: "on" }
    EMAIL@{ img: "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAEAAAABACAYAAACqaXHeAAAEzklEQVR4nO2bTWwUZRzGn8Gg0dC1xLVKTDQx0eCJhQMHFdxG5EAP3Xoh0UtJjQcFwRNNxIixieXWCnowNuWiCRfYHsoBMZ2KeuCA7UmCiYkmpgprWHeJRo2OzzPMLLOfzOzS7XzsL5md/7vb+Xif9//xzkcNJJyeAFza4rpl9f9TxrAF5LiTflhcDGT40+pjYYnHKvLYRR47v74PcxsNo8hfAsPtg1EoWbn/gIM0swgX5jpgOp0y8rR941uAa2Ura1l4h2YW4cY0DLz7YJ9hwge+BLhasma5GkWUMDA10Ge8SaslLQVw4vwMzSyiicn8MNIqPzQVwO58CQv8iwyb0YUJc30Kg81EaCoA3X6BqyzigTmQMga5rsPgUgc7P8vVKOKEgWnmhEO0qqgTwMn2CzRjB6vDYG11qBOAo6/OZxFP6kLB4FLBmeQo68eWdcCId7JUJQBH3wTwHJfYYgFzD6WMHE2bigB22SvjOs3Yw7nBRrcsVgTg6I8CmOWSBPYxF5wEqQjwa8nKszFMM/ZYnjBgn29CDzAR8/j3sEgPyILcEuB361u2MjQDcePPv3Hq3BK+/6mAG3/8xW9Wnw333YMnHk1j7+4MNtx7N78JCKfHA/cbW2mxyw70AIurQKjT48fPYqVQYqv7bEqnMHlgjy1GUOgBdt/tDxFUAI38/mOnceXHAluwT0Ij0w1WrpXwy29lWsCTj6Vx4vCLgT2hYwEuXf6ZApyhxdtDL+3A3he20Ooepz5fxvRnF2iBAoxg2+ZHaPmnYwFm5i5iJn+RFvDN7H5+dhd54O7XPqYFjOW2Y2x4Oy3/rIoAOqmJT87b4RD0hG6Hjqecc+SVXRV3f3rfCX6GSADvdzu3PV51su0iUcc/mLdDTng7GzoBdLKvT562R0p0kqWF9uOtMtrPh+O3El7oBBAS4T2GwYVLP7AF9LEyKEnueWYzW/45+/VlO5xctP2hl3dWOi9CKYCLN0uLoWefwltjz9NqjQTUdvNffcfWTSRgoyoTagGE4lbxq04J1ezJA0N4+IE+tupRbR8/Pl+ZW2i05fJy/UaEXgChznvzgkLifeaF2rqtkJmY+QJlZzq9lb8fe2PIFqEZkRDARW6tsHDxnrR3X0LuLre/HZESQCixTX36pe0VQqVSF1AKFaHRfpulcwe/90PkBBAKhYmZ8/bai+L8yNgue+2XSAog5AHeUtmoxPkhsgK4KCSEBGiHyAvQKT0BegL0BOBnT4CeAGsuwLmPXg1cwztFc4k1vSWm6Wuib4pqBLxXebr7synd+DL3TrNSKHNpfJfILx0LINT5w7ze13X8WqD7CrpklghBaSTAEleB/VieoEdjVyiGruy6gR7AyOV1lynoyDssU4AM11UCmEjyw9He4/GkvyCR+FdkBL3ARMzzgOVxf1ElQOJfkxMx94JFxn4WHuoESPyrsuJq2ZpisBykGR/8viztErNQqHN9l6YCOGXRRBvT45CxzLKXdcteLU0FEI4IeZpR9YRFdj7XrPOipQAukcwJTWK+Fl8CCKc6HEX4vWGR2f5obbZvhm8BXDRZ+hcY5YbDbIYGizO8u4CT3kmOH9iP9nDyQ44HznEn/fxKyxYu3UDP2Ys8dpHH1r/O5lvFeSu4fbJJvAD/A9DMBm6KpX5vAAAAAElFTkSuQmCC", label: "Gmail · 寄整理稿", pos: "b", h: 32, w: 32, constraint: "on" }
    RAW --> GEMINI -->|筆記／會議紀錄| VAULT -->|轉成 HTML| EMAIL
  end
  INPUT -->|本機寫入或 Syncthing 同步| LOCAL
  LOCAL -->|逐字稿| DELIVERY
  style INPUT fill:#eef5ff,stroke:#a7bfe4,color:#243b57
  style LOCAL fill:#ecf6ef,stroke:#9bbba8,color:#243b57
  style DELIVERY fill:#fff4e8,stroke:#d8bda0,color:#243b57
  %% Ionicons · 內嵌 PNG 讓 GitHub 的 Mermaid 檢視器載入圖示。
```

架構圖示採用 [Ionicons](https://ionic.io/ionicons)（[MIT 授權](docs/IONICONS-LICENSE.txt)）。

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