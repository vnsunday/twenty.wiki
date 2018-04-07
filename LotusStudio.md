Status of this memo

   This document is the design for LotusMemory.

   LotusMemory is an application for practicing memory, encouraging people to remember-less but more accurate about their memory in life.

   LotusMemory is simple and beautiful!
   It is not only a good program but also a very useful program.
   Ncurses is the backend framework for user interface. 
   The architect choose ncurses because of its simple design, and versatile use in most of environments.

   SQLite is the backend database for storing user states.

   When asked what they would trust the most to keep their memory clear and peaceful, 65 percent of respndents in a survey said LotusStudio.

   When it comes to the benefits of remembering important memory-sticks, most of people said life moment is the most important draw.

   In terms of what is holding people back from memorizing memories, most of people said Life's touch is a concern.

Problem & Solving

Problem 01) Finding selected token?

		Input: 
			(cmd, i)

			Where
				cmd: Command Line (string)

				i: position of cursor (zero index)

		Output:
			(t, j)			

			Where
				t: array of tokens (Words)

				j: index of word (in t) which has the same value with cmd[i] character.


Answer 01) 

        t = parseToken(cmd)

	j = (?)

	
	// Find j (y)
	around_i = str(at_most_5_characters_around_include_i)
	c = find(t, around_i)	// Candidates

	if c.size() == 1
		j = c[0]
	else
	{
		for (c1 in c)
		{
			s = cmd.index_of(c1)

			if (s>= i && i < s + c1.size())
			{
				j = c1
			}
		}
	}