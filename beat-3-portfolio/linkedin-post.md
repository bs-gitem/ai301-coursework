I found and fixed a mistake in the documentation for agentling, which is an open-source Python library for building AI agents. Its README, the project's main documentation guide, described the wrong error when an AI model returned invalid instructions, so I corrected it.

I didn't want to just assume the documentation was wrong. I wrote a small test script first and made sure I could see the problem happen myself. After that I changed the one row that needed fixing and sent in my pull request, which is a proposed change for the maintainer to review. The project's maintainer reviewed it and merged it about 12 hours after I opened it.

I also built a voice guard tool that checks my writing before I post it. It flagged a part of my pull request description that was longer than it needed to be, so I shortened it.

This showed me why it's important to prove an issue before fixing anything and to check your own work too. It was one small documentation change, but the README now tells developers which error to expect.

https://github.com/lunarstack-co/agentling/pull/37

#OpenSource #Python #AI
