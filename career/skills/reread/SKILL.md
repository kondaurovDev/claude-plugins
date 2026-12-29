---
name: reread
description: Read the person's saved Career vacancies again by today's rules, here on their own Claude, and save each reading under its vacancy. Use when the person asks to reread, re-save or refresh their saved vacancies («пересохранить вакансии», «перечитать вакансии»), or to read one vacancy again.
---

# Reading saved vacancies again

Career reads a posting into what it asks, and resumes are written against that. The rules of
that reading change; a vacancy read by older ones can be read again here, by you, instead of
by the app's own model. The rules come from the app each time (`vacancy_reading`), and the
app holds every line you save to the posting's own text (`vacancy_save`).

## Which

`vacancies` with `oldReading`: the active ones read by older rules or never read, twenty at
a time, with how many there are in all. Say that number to the person before starting. A
vacancy saved again leaves that list, so the next call gives the next ones.

## Three first, by you

Read the first three yourself: `vacancy_reading` with the id, the reading by its rules,
`vacancy_save` with the id, the reading and `reader` (your model and effort). Then show the
person each of the three — the lines kept, in the posting's order, and how many were left
out — and go on only on their yes.

## The rest, by readers

Each window reads few postings, so that the last is read as closely as the first:

- Give the `posting-reader` agent five ids at a time, three or four agents at once; start
  the next ones as these return. Give each only the ids.
- Keep what each returns: a line a vacancy. One that failed is tried once more, alone.
- Where there are no agents (chat on the web and on the phone), read them yourself, five in
  a conversation, and say that the rest wait for the next one.

## At the end

Say how many were read, how many lines were kept and left out in all, and name the vacancies
that could not be read and why. A vacancy the person wants to apply to has its profile
match counted again by the app, and its draft resume may be written again: say so once.
