# Ask the Stage

Live Q&A wall for a demo stage. Anyone can post a question (280 characters) and upvote. The list re-sorts by votes, then newest, for everyone at once.

Built for Supabase Builder Day, New York City. Uses Supabase Database and Realtime.

## Run

`index.html` is static. It loads `config.js`, which must set:

```js
window.SUPABASE_URL = "https://YOUR_PROJECT.supabase.co";
window.SUPABASE_ANON_KEY = "YOUR_ANON_KEY";
```

The anon key is the public client key. Serve the folder over HTTP (Vercel does this) and open `index.html`.

## Schema

```sql
create table public.questions (
  id uuid primary key default gen_random_uuid(),
  body text not null check (char_length(body) between 1 and 280),
  votes int not null default 0,
  created_at timestamptz not null default now()
);
alter table public.questions enable row level security;
create policy "read" on public.questions for select to anon using (true);
create policy "ask" on public.questions for insert to anon with check (votes = 0);
create or replace function public.upvote(qid uuid) returns void
  language sql security definer set search_path = public as $$
  update public.questions set votes = votes + 1 where id = qid
$$;
grant execute on function public.upvote(uuid) to anon;
alter publication supabase_realtime add table public.questions;
```
