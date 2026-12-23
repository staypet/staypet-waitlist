# 스테이펫 대기자 리스트 (웹앱)

스테이펫 미용 매장의 취소자리 대기자 명단을 기록하고, 취소자리가 났을 때 안내할 대기자를 찾아 전화·문자로 연락할 수 있는 웹앱입니다.

- 주소: https://staypet.github.io/staypet-waitlist/
- 접속: Supabase Auth의 **매장 계정(이메일·비밀번호)** 으로만 로그인할 수 있습니다. 회원가입은 없습니다.
- 데이터: Supabase `public.waitlist` 테이블 — 매장 기기끼리 10초마다 자동 동기화
- 휴대폰 홈 화면에 추가하면 앱처럼 열립니다.
- 화면의 `전화 걸기`(`tel:`)와 `문자 보내기`(`sms:`) 버튼으로 휴대폰 기본 전화·문자 앱을 바로 엽니다.

## Supabase 설정

### 1) 테이블과 RLS (로그인한 매장 계정만 접근)

```sql
create table if not exists public.waitlist (
  id text primary key,
  dog text not null,
  breed text,
  phone text not null,
  service text,
  staff text,
  day text,
  time text,
  memo text,
  status text default 'wait',
  created_at bigint not null,
  notified_at bigint
);

alter table public.waitlist enable row level security;

-- 예전 공개 정책이 있으면 제거
drop policy if exists "allow_all_waitlist" on public.waitlist;

-- 로그인한 계정(authenticated)만 허용
drop policy if exists "allow_authenticated_waitlist" on public.waitlist;
create policy "allow_authenticated_waitlist" on public.waitlist
  for all to authenticated
  using (true)
  with check (true);

-- 공개 키(anon)의 직접 접근 차단
revoke all on public.waitlist from anon;
grant select, insert, update, delete on public.waitlist to authenticated;
```

### 2) 매장 계정

Supabase Dashboard → Authentication → Users 에서 매장에서 쓸 계정(2개)을 추가하고, 이메일 인증 없이 바로 로그인할 수 있도록 Auto Confirm을 켜 주세요.

> **중요:** 계정을 만든 뒤에는 Authentication → Sign In / Providers 에서 **Allow new users to sign up(새 사용자 가입 허용)** 을 반드시 꺼 주세요. 이 설정이 켜져 있으면 공개 키(`sb_publishable_...`)를 아는 누구나 직접 가입해 `authenticated` 권한으로 이 테이블을 읽을 수 있습니다. 이 앱에는 회원가입 화면이 없습니다.
