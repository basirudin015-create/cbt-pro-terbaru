-- ============================================================================
-- CBT PRO — VERSI SUPABASE (PostgreSQL + Storage + RPC SECURITY DEFINER)
-- Jalankan SELURUH isi file ini satu kali di Supabase SQL Editor.
-- Mendukung 100% fitur CBT Pro:
-- - Kelas 1-12, Zona Waktu WIB/WITA/WIT, Single-Login & Reset Login
-- - 5 Jenis Soal: PG, PGK, Menjodohkan, Benar/Salah, Essay (Koreksi Manual)
-- - Pengacakan Soal & Opsi Merata, Auto-Save, Server-Side Timer & Grading
-- - Deteksi Kecurangan Pindah Tab, Monitoring Real-Time, Analisis Butir 27%
-- ============================================================================

CREATE EXTENSION IF NOT EXISTS pgcrypto;

-- ============================================================================
-- 1. STRUKTUR 18 TABEL DATABASE (PascalCase JSON-Compatible)
-- ============================================================================

CREATE TABLE IF NOT EXISTS public.settings (
  "Key" TEXT PRIMARY KEY,
  "Value" TEXT,
  "UpdatedAt" TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS public.users (
  "UserID" TEXT PRIMARY KEY,
  "Username" TEXT UNIQUE NOT NULL,
  "PasswordHash" TEXT NOT NULL,
  "Role" TEXT NOT NULL CHECK ("Role" IN ('GURU', 'SISWA')),
  "RefID" TEXT NOT NULL,
  "FullName" TEXT NOT NULL,
  "IsActive" TEXT DEFAULT 'TRUE',
  "CreatedAt" TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS public.user_sessions (
  "token" TEXT PRIMARY KEY,
  "UserID" TEXT NOT NULL,
  "Role" TEXT NOT NULL,
  "session_json" JSONB NOT NULL,
  "expires_at" TIMESTAMPTZ NOT NULL
);
CREATE INDEX IF NOT EXISTS idx_sessions_user ON public.user_sessions ("UserID", "Role");

CREATE TABLE IF NOT EXISTS public.teachers (
  "TeacherID" TEXT PRIMARY KEY,
  "NIP" TEXT DEFAULT '',
  "FullName" TEXT NOT NULL,
  "Username" TEXT NOT NULL,
  "SubjectIDs" TEXT DEFAULT '',
  "Phone" TEXT DEFAULT '',
  "CreatedAt" TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS public.classes (
  "ClassID" TEXT PRIMARY KEY,
  "ClassName" TEXT NOT NULL,
  "GradeLevel" TEXT NOT NULL,
  "CreatedAt" TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS public.subjects (
  "SubjectID" TEXT PRIMARY KEY,
  "SubjectCode" TEXT NOT NULL,
  "SubjectName" TEXT NOT NULL,
  "CreatedAt" TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS public.students (
  "StudentID" TEXT PRIMARY KEY,
  "NIS" TEXT UNIQUE NOT NULL,
  "NISN" TEXT DEFAULT '',
  "FullName" TEXT NOT NULL,
  "ClassID" TEXT NOT NULL,
  "ClassName" TEXT NOT NULL,
  "Username" TEXT NOT NULL,
  "CreatedAt" TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS public.question_banks (
  "BankID" TEXT PRIMARY KEY,
  "BankTitle" TEXT NOT NULL,
  "TeacherID" TEXT NOT NULL,
  "TeacherName" TEXT DEFAULT '',
  "SubjectID" TEXT NOT NULL,
  "SubjectName" TEXT DEFAULT '',
  "ClassLevel" TEXT NOT NULL,
  "Topic" TEXT DEFAULT '',
  "LearningObjective" TEXT DEFAULT '',
  "CreatedAt" TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS public.questions (
  "QuestionID" TEXT PRIMARY KEY,
  "BankID" TEXT NOT NULL,
  "QuestionType" TEXT NOT NULL,
  "QuestionText" TEXT DEFAULT '',
  "QuestionImageURL" TEXT DEFAULT '',
  "Difficulty" TEXT DEFAULT 'Sedang',
  "Weight" DOUBLE PRECISION DEFAULT 1,
  "AnswerKeyJSON" TEXT DEFAULT '',
  "ScoringMode" TEXT DEFAULT 'PARTIAL',
  "Discussion" TEXT DEFAULT '',
  "CreatedAt" TIMESTAMPTZ DEFAULT NOW(),
  "UpdatedAt" TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX IF NOT EXISTS idx_questions_bank ON public.questions ("BankID");

CREATE TABLE IF NOT EXISTS public.question_options (
  "OptionID" TEXT PRIMARY KEY,
  "QuestionID" TEXT NOT NULL,
  "OptionLabel" TEXT NOT NULL,
  "OptionText" TEXT DEFAULT '',
  "OptionImageURL" TEXT DEFAULT '',
  "PairText" TEXT DEFAULT '',
  "IsCorrect" TEXT DEFAULT 'FALSE'
);
CREATE INDEX IF NOT EXISTS idx_options_q ON public.question_options ("QuestionID");

CREATE TABLE IF NOT EXISTS public.exams (
  "ExamID" TEXT PRIMARY KEY,
  "ExamTitle" TEXT NOT NULL,
  "SubjectID" TEXT NOT NULL,
  "SubjectName" TEXT DEFAULT '',
  "ClassIDs" TEXT DEFAULT '',
  "TeacherID" TEXT NOT NULL,
  "TeacherName" TEXT DEFAULT '',
  "ExamDate" TEXT NOT NULL,
  "StartTime" TEXT NOT NULL,
  "EndTime" TEXT NOT NULL,
  "DurationMinutes" INT DEFAULT 60,
  "QuestionCount" INT DEFAULT 0,
  "BankID" TEXT NOT NULL,
  "SelectionMethod" TEXT DEFAULT 'RANDOM',
  "RandomizeQuestions" TEXT DEFAULT 'TRUE',
  "RandomizeOptions" TEXT DEFAULT 'TRUE',
  "MaxAttempts" INT DEFAULT 1,
  "MaxCheatViolations" INT DEFAULT 0,
  "MinSubmitMinutes" INT DEFAULT 0,
  "Token" TEXT DEFAULT '',
  "ShowScore" TEXT DEFAULT 'TRUE',
  "ShowDiscussion" TEXT DEFAULT 'FALSE',
  "KKM" DOUBLE PRECISION DEFAULT 75,
  "Status" TEXT DEFAULT 'Draft',
  "CreatedAt" TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS public.exam_questions (
  "ExamQuestionID" TEXT PRIMARY KEY,
  "ExamID" TEXT NOT NULL,
  "QuestionID" TEXT NOT NULL,
  "OrderNumber" INT DEFAULT 1,
  "QuestionSnapshotJSON" TEXT DEFAULT ''
);
CREATE INDEX IF NOT EXISTS idx_eq_exam ON public.exam_questions ("ExamID");
ALTER TABLE public.exams ADD COLUMN IF NOT EXISTS "MaxCheatViolations" INT DEFAULT 0;
ALTER TABLE public.exams ADD COLUMN IF NOT EXISTS "MinSubmitMinutes" INT DEFAULT 0;

CREATE TABLE IF NOT EXISTS public.exam_participants (
  "ParticipantID" TEXT PRIMARY KEY,
  "ExamID" TEXT NOT NULL,
  "StudentID" TEXT NOT NULL,
  "NIS" TEXT DEFAULT '',
  "StudentName" TEXT DEFAULT '',
  "ClassName" TEXT DEFAULT '',
  "AttemptNumber" INT DEFAULT 1,
  "StartTime" TEXT DEFAULT '',
  "ServerDeadline" TIMESTAMPTZ NOT NULL,
  "SubmitTime" TEXT DEFAULT '',
  "Status" TEXT DEFAULT 'IN_PROGRESS',
  "QuestionOrderJSON" TEXT DEFAULT '[]',
  "OptionOrderJSON" TEXT DEFAULT '{}'
);
CREATE INDEX IF NOT EXISTS idx_part_ex_stu ON public.exam_participants ("ExamID", "StudentID");

CREATE TABLE IF NOT EXISTS public.answers (
  "AnswerID" TEXT PRIMARY KEY,
  "ParticipantID" TEXT NOT NULL,
  "ExamID" TEXT NOT NULL,
  "StudentID" TEXT NOT NULL,
  "QuestionID" TEXT NOT NULL,
  "StudentAnswerJSON" TEXT DEFAULT '',
  "IsDoubt" TEXT DEFAULT 'FALSE',
  "ScoreObtained" DOUBLE PRECISION DEFAULT 0,
  "MaxScore" DOUBLE PRECISION DEFAULT 0,
  "IsCorrect" TEXT DEFAULT 'FALSE',
  "UpdatedAt" TEXT DEFAULT ''
);
CREATE INDEX IF NOT EXISTS idx_ans_part_q ON public.answers ("ParticipantID", "QuestionID");

CREATE TABLE IF NOT EXISTS public.results (
  "ResultID" TEXT PRIMARY KEY,
  "ParticipantID" TEXT NOT NULL,
  "ExamID" TEXT NOT NULL,
  "StudentID" TEXT NOT NULL,
  "NIS" TEXT DEFAULT '',
  "StudentName" TEXT DEFAULT '',
  "ClassID" TEXT DEFAULT '',
  "ClassName" TEXT DEFAULT '',
  "TotalScoreObtained" DOUBLE PRECISION DEFAULT 0,
  "TotalMaxScore" DOUBLE PRECISION DEFAULT 0,
  "FinalGrade" DOUBLE PRECISION DEFAULT 0,
  "CorrectCount" INT DEFAULT 0,
  "WrongCount" INT DEFAULT 0,
  "UnansweredCount" INT DEFAULT 0,
  "IsPassed" TEXT DEFAULT 'BELUM TUNTAS',
  "SubmitTime" TEXT DEFAULT ''
);
CREATE INDEX IF NOT EXISTS idx_res_exam ON public.results ("ExamID");

CREATE TABLE IF NOT EXISTS public.item_analysis (
  "AnalysisID" TEXT PRIMARY KEY,
  "ExamID" TEXT NOT NULL,
  "QuestionID" TEXT NOT NULL,
  "QuestionNumber" INT DEFAULT 1,
  "QuestionType" TEXT DEFAULT '',
  "TotalParticipants" INT DEFAULT 0,
  "FullCorrectCount" INT DEFAULT 0,
  "DifficultyIndexP" DOUBLE PRECISION DEFAULT 0,
  "DifficultyCategory" TEXT DEFAULT '',
  "DiscIndexD" DOUBLE PRECISION DEFAULT 0,
  "DiscCategory" TEXT DEFAULT '',
  "OptionDistributionJSON" TEXT DEFAULT '{}',
  "InactiveDistractors" TEXT DEFAULT '-',
  "Recommendation" TEXT DEFAULT '',
  "AnalysisNote" TEXT DEFAULT '',
  "CalculatedAt" TEXT DEFAULT ''
);
CREATE INDEX IF NOT EXISTS idx_anl_exam ON public.item_analysis ("ExamID");

CREATE TABLE IF NOT EXISTS public.activity_logs (
  "LogID" TEXT PRIMARY KEY,
  "Timestamp" TEXT DEFAULT '',
  "UserID" TEXT DEFAULT '',
  "Username" TEXT DEFAULT '',
  "Role" TEXT DEFAULT '',
  "Action" TEXT DEFAULT '',
  "Details" TEXT DEFAULT ''
);

CREATE TABLE IF NOT EXISTS public.cheat_logs (
  "LogID" TEXT PRIMARY KEY,
  "Timestamp" TEXT DEFAULT '',
  "ExamID" TEXT NOT NULL,
  "ParticipantID" TEXT NOT NULL,
  "StudentID" TEXT NOT NULL,
  "NIS" TEXT DEFAULT '',
  "StudentName" TEXT DEFAULT '',
  "ClassName" TEXT DEFAULT '',
  "ViolationType" TEXT DEFAULT 'PINDAH_TAB',
  "ViolationCount" INT DEFAULT 1
);
CREATE INDEX IF NOT EXISTS idx_cheat_exam ON public.cheat_logs ("ExamID");

-- ============================================================================
-- 2. KEAMANAN ROW LEVEL SECURITY (RLS) — BLOKIR AKSES LANGSUNG DARI BROWSER
--    Semua akses data wajib melewati fungsi RPC cbt_api() (SECURITY DEFINER)
-- ============================================================================

ALTER TABLE public.settings ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.users ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.user_sessions ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.teachers ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.classes ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.subjects ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.students ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.question_banks ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.questions ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.question_options ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.exams ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.exam_questions ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.exam_participants ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.answers ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.results ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.item_analysis ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.activity_logs ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.cheat_logs ENABLE ROW LEVEL SECURITY;

-- ============================================================================
-- 3. SUPABASE STORAGE BUCKET UNTUK LOGO & GAMBAR SOAL (cbt-assets)
-- ============================================================================

INSERT INTO storage.buckets (id, name, public)
VALUES ('cbt-assets', 'cbt-assets', true)
ON CONFLICT (id) DO UPDATE SET public = true;

DROP POLICY IF EXISTS "cbt_assets_public_read" ON storage.objects;
CREATE POLICY "cbt_assets_public_read" ON storage.objects
  FOR SELECT USING (bucket_id = 'cbt-assets');

DROP POLICY IF EXISTS "cbt_assets_public_insert" ON storage.objects;
CREATE POLICY "cbt_assets_public_insert" ON storage.objects
  FOR INSERT WITH CHECK (bucket_id = 'cbt-assets');

-- ============================================================================
-- 4. DATA AWAL (SETTINGS, ADMIN DEFAULT, MAPEL & KELAS CONTOH)
-- ============================================================================

INSERT INTO public.settings ("Key", "Value") VALUES
  ('SCHOOL_NAME', 'SMP NEGERI UNGGULAN NUSANTARA'),
  ('SCHOOL_LOGO', 'https://cdn-icons-png.flaticon.com/512/3135/3135755.png'),
  ('SCHOOL_ADDRESS', 'Jl. Pendidikan Raya No. 1, Indonesia'),
  ('PRINCIPAL_NAME', 'Drs. H. Ahmad Sulaiman, M.Pd.'),
  ('PRINCIPAL_NIP', '196805121994031005'),
  ('ACADEMIC_YEAR', '2026/2027'),
  ('SEMESTER', 'Ganjil'),
  ('TIMEZONE', 'WIB')
ON CONFLICT ("Key") DO NOTHING;

INSERT INTO public.teachers ("TeacherID", "NIP", "FullName", "Username", "SubjectIDs", "Phone") VALUES
  ('TCH-ADMIN01', '198501012010011001', 'Administrator CBT', 'admin', 'ALL', '081234567890')
ON CONFLICT ("TeacherID") DO NOTHING;

-- Akun Default: admin / admin123
INSERT INTO public.users ("UserID", "Username", "PasswordHash", "Role", "RefID", "FullName", "IsActive") VALUES
  ('USR-ADMIN01', 'admin', encode(extensions.digest('admin123|CBT_PRO_SECURE_SALT_2026_#99', 'sha256'), 'hex'), 'GURU', 'TCH-ADMIN01', 'Administrator CBT', 'TRUE')
ON CONFLICT ("UserID") DO NOTHING;

INSERT INTO public.subjects ("SubjectID", "SubjectCode", "SubjectName") VALUES
  ('SUB-001', 'IPA', 'Ilmu Pengetahuan Alam'),
  ('SUB-002', 'MAT', 'Matematika'),
  ('SUB-003', 'BIN', 'Bahasa Indonesia'),
  ('SUB-004', 'BIG', 'Bahasa Inggris'),
  ('SUB-005', 'INF', 'Informatika')
ON CONFLICT ("SubjectID") DO NOTHING;

INSERT INTO public.classes ("ClassID", "ClassName", "GradeLevel") VALUES
  ('CLS-7A', 'VII-A', '7'),
  ('CLS-7B', 'VII-B', '7'),
  ('CLS-8A', 'VIII-A', '8'),
  ('CLS-9A', 'IX-A', '9')
ON CONFLICT ("ClassID") DO NOTHING;

-- ============================================================================
-- 5. FUNGSI HELPER INTERNAL PL/pgSQL
-- ============================================================================

CREATE OR REPLACE FUNCTION public.cbt_gen_id(p_prefix TEXT)
RETURNS TEXT LANGUAGE sql SECURITY DEFINER SET search_path = public, extensions AS $$
  SELECT p_prefix || '-' || upper(encode(gen_random_bytes(5), 'hex'));
$$;

CREATE OR REPLACE FUNCTION public.cbt_hash_password(p_plain TEXT)
RETURNS TEXT LANGUAGE sql SECURITY DEFINER SET search_path = public, extensions AS $$
  SELECT encode(digest(trim(coalesce(p_plain, '')) || '|CBT_PRO_SECURE_SALT_2026_#99', 'sha256'), 'hex');
$$;


CREATE OR REPLACE FUNCTION public.cbt_is_admin(p_sess JSONB)
RETURNS BOOLEAN LANGUAGE sql IMMUTABLE AS $$
  SELECT coalesce((p_sess->>'IsAdmin')::boolean, false)
      OR lower(coalesce(p_sess->>'Username', '')) = 'admin'
      OR upper(trim(coalesce(p_sess->>'SubjectIDs', ''))) = 'ALL';
$$;

CREATE OR REPLACE FUNCTION public.cbt_allowed_subjects(p_sess JSONB)
RETURNS TEXT[] LANGUAGE sql IMMUTABLE AS $$
  SELECT array_remove(string_to_array(regexp_replace(coalesce(p_sess->>'SubjectIDs', ''), '\s+', '', 'g'), ','), '');
$$;

CREATE OR REPLACE FUNCTION public.cbt_require_admin(p_sess JSONB)
RETURNS VOID LANGUAGE plpgsql IMMUTABLE AS $$
BEGIN
  IF NOT public.cbt_is_admin(p_sess) THEN
    RAISE EXCEPTION 'Akses Ditolak: Fitur ini hanya untuk Administrator.';
  END IF;
END;
$$;

CREATE OR REPLACE FUNCTION public.cbt_assert_subject_allowed(p_sess JSONB, p_sid TEXT)
RETURNS VOID LANGUAGE plpgsql IMMUTABLE AS $$
BEGIN
  IF public.cbt_is_admin(p_sess) THEN RETURN; END IF;
  IF coalesce(trim(p_sid), '') = '' OR NOT (trim(p_sid) = ANY(public.cbt_allowed_subjects(p_sess))) THEN
    RAISE EXCEPTION 'Akses Ditolak: Anda hanya dapat mengelola mata pelajaran yang Anda ampu.';
  END IF;
END;
$$;

CREATE OR REPLACE FUNCTION public.cbt_is_true(p_val TEXT)
RETURNS BOOLEAN LANGUAGE sql IMMUTABLE AS $$
  SELECT upper(trim(coalesce(p_val, ''))) IN ('TRUE', '1', 'YES', 'ON', 'T');
$$;

CREATE OR REPLACE FUNCTION public.cbt_get_tz_iana()
RETURNS TEXT LANGUAGE plpgsql SECURITY DEFINER SET search_path = public AS $$
DECLARE
  v_code TEXT;
BEGIN
  SELECT "Value" INTO v_code FROM public.settings WHERE "Key" = 'TIMEZONE' LIMIT 1;
  IF upper(coalesce(v_code, 'WIB')) = 'WITA' THEN RETURN 'Asia/Makassar'; END IF;
  IF upper(coalesce(v_code, 'WIB')) = 'WIT' THEN RETURN 'Asia/Jayapura'; END IF;
  RETURN 'Asia/Jakarta';
END;
$$;

CREATE OR REPLACE FUNCTION public.cbt_get_tz_code()
RETURNS TEXT LANGUAGE plpgsql SECURITY DEFINER SET search_path = public AS $$
DECLARE
  v_code TEXT;
BEGIN
  SELECT "Value" INTO v_code FROM public.settings WHERE "Key" = 'TIMEZONE' LIMIT 1;
  IF upper(coalesce(v_code, 'WIB')) IN ('WIB', 'WITA', 'WIT') THEN RETURN upper(v_code); END IF;
  RETURN 'WIB';
END;
$$;

CREATE OR REPLACE FUNCTION public.cbt_get_tz_offset()
RETURNS TEXT LANGUAGE plpgsql SECURITY DEFINER SET search_path = public AS $$
DECLARE
  v_code TEXT := public.cbt_get_tz_code();
BEGIN
  IF v_code = 'WITA' THEN RETURN '+08:00'; END IF;
  IF v_code = 'WIT' THEN RETURN '+09:00'; END IF;
  RETURN '+07:00';
END;
$$;

CREATE OR REPLACE FUNCTION public.cbt_now_str()
RETURNS TEXT LANGUAGE sql SECURITY DEFINER SET search_path = public AS $$
  SELECT to_char(NOW() AT TIME ZONE public.cbt_get_tz_iana(), 'YYYY-MM-DD HH24:MI:SS');
$$;

CREATE OR REPLACE FUNCTION public.cbt_get_public_settings()
RETURNS JSONB LANGUAGE plpgsql SECURITY DEFINER SET search_path = public AS $$
DECLARE
  v_map JSONB := '{}'::jsonb;
  r RECORD;
BEGIN
  FOR r IN SELECT "Key", "Value" FROM public.settings LOOP
    v_map := jsonb_set(v_map, ARRAY[r."Key"], to_jsonb(coalesce(r."Value", '')));
  END LOOP;
  RETURN jsonb_build_object(
    'SCHOOL_NAME',    coalesce(v_map->>'SCHOOL_NAME', 'SMP NEGERI UNGGULAN NUSANTARA'),
    'SCHOOL_LOGO',    coalesce(v_map->>'SCHOOL_LOGO', 'https://cdn-icons-png.flaticon.com/512/3135/3135755.png'),
    'SCHOOL_ADDRESS', coalesce(v_map->>'SCHOOL_ADDRESS', 'Jl. Pendidikan Raya No. 1'),
    'PRINCIPAL_NAME', coalesce(v_map->>'PRINCIPAL_NAME', '-'),
    'PRINCIPAL_NIP',  coalesce(v_map->>'PRINCIPAL_NIP', '-'),
    'ACADEMIC_YEAR',  coalesce(v_map->>'ACADEMIC_YEAR', '2026/2027'),
    'SEMESTER',       coalesce(v_map->>'SEMESTER', 'Ganjil'),
    'TIMEZONE',       coalesce(v_map->>'TIMEZONE', 'WIB')
  );
END;
$$;

CREATE OR REPLACE FUNCTION public.cbt_require_auth(p_token TEXT, p_roles TEXT[])
RETURNS JSONB LANGUAGE plpgsql SECURITY DEFINER SET search_path = public AS $$
DECLARE
  v_sess JSONB;
  v_role TEXT;
BEGIN
  IF coalesce(trim(p_token), '') = '' THEN
    RAISE EXCEPTION 'Sesi tidak ditemukan. Silakan login kembali.';
  END IF;
  SELECT session_json, "Role" INTO v_sess, v_role
  FROM public.user_sessions
  WHERE token = p_token AND expires_at > NOW()
  LIMIT 1;

  IF v_sess IS NULL THEN
    RAISE EXCEPTION 'Sesi Anda telah berakhir. Silakan login kembali.';
  END IF;

  UPDATE public.user_sessions SET expires_at = NOW() + INTERVAL '6 hours' WHERE token = p_token;

  IF array_length(p_roles, 1) IS NOT NULL AND NOT (v_role = ANY(p_roles)) THEN
    RAISE EXCEPTION 'Akses Ditolak: Anda tidak memiliki izin untuk fitur ini.';
  END IF;
  RETURN v_sess;
END;
$$;

CREATE OR REPLACE FUNCTION public.cbt_check_exam_open(p_exam public.exams)
RETURNS JSONB LANGUAGE plpgsql SECURITY DEFINER SET search_path = public AS $$
DECLARE
  v_tz_code TEXT := public.cbt_get_tz_code();
  v_offset TEXT := public.cbt_get_tz_offset();
  v_start TIMESTAMPTZ;
  v_end TIMESTAMPTZ;
BEGIN
  IF p_exam."Status" = 'Draft' THEN
    RETURN jsonb_build_object('open', false, 'reason', 'Ujian masih berstatus Draft.');
  END IF;
  IF p_exam."Status" = 'Selesai' THEN
    RETURN jsonb_build_object('open', false, 'reason', 'Ujian telah ditutup oleh Guru.');
  END IF;

  v_start := (p_exam."ExamDate" || ' ' || left(p_exam."StartTime", 5) || ':00' || v_offset)::timestamptz;
  v_end   := (p_exam."ExamDate" || ' ' || left(p_exam."EndTime", 5) || ':59' || v_offset)::timestamptz;

  IF NOW() < v_start THEN
    RETURN jsonb_build_object('open', false, 'reason', 'Belum dimulai (Mulai: ' || p_exam."ExamDate" || ' ' || left(p_exam."StartTime",5) || ' ' || v_tz_code || ').');
  END IF;
  IF NOW() > v_end THEN
    RETURN jsonb_build_object('open', false, 'reason', 'Batas waktu jadwal ujian telah berakhir.');
  END IF;
  RETURN jsonb_build_object('open', true, 'reason', 'Ujian sedang berlangsung.');
END;
$$;

CREATE OR REPLACE FUNCTION public.cbt_grade_question(p_snap JSONB, p_stu_ans JSONB)
RETURNS JSONB LANGUAGE plpgsql IMMUTABLE AS $$
DECLARE
  v_w DOUBLE PRECISION := coalesce((p_snap->>'Weight')::double precision, 1);
  v_t TEXT := coalesce(p_snap->>'QuestionType', 'PG');
  v_mode TEXT := coalesce(p_snap->>'ScoringMode', 'PARTIAL');
  v_key JSONB := p_snap->'AnswerKey';
  v_ok BOOLEAN;
  v_k_arr TEXT[];
  v_s_arr TEXT[];
  v_corr INT := 0;
  v_wrong INT := 0;
  v_tot INT := 0;
  v_sc DOUBLE PRECISION := 0;
  v_lbl TEXT;
  v_kv TEXT;
  v_sv TEXT;
BEGIN
  IF v_t = 'ESSAY' THEN
    RETURN jsonb_build_object(
      'score', 0, 'max', v_w, 'full', false,
      'empty', (p_stu_ans IS NULL OR jsonb_typeof(p_stu_ans) = 'null' OR trim(coalesce(p_stu_ans #>> '{}', '')) = ''),
      'manual', true
    );
  END IF;

  IF p_stu_ans IS NULL OR jsonb_typeof(p_stu_ans) = 'null'
     OR (jsonb_typeof(p_stu_ans) = 'string' AND trim(p_stu_ans #>> '{}') = '')
     OR (jsonb_typeof(p_stu_ans) = 'array' AND jsonb_array_length(p_stu_ans) = 0)
     OR (jsonb_typeof(p_stu_ans) = 'object' AND p_stu_ans = '{}'::jsonb) THEN
    RETURN jsonb_build_object('score', 0, 'max', v_w, 'full', false, 'empty', true, 'manual', false);
  END IF;

  IF v_t = 'PG' THEN
    v_ok := upper(trim(p_stu_ans #>> '{}')) = upper(trim(v_key #>> '{}'));
    RETURN jsonb_build_object('score', CASE WHEN v_ok THEN v_w ELSE 0 END, 'max', v_w, 'full', v_ok, 'empty', false, 'manual', false);
  END IF;

  IF v_t = 'PGK' THEN
    SELECT coalesce(array_agg(upper(trim(val))), ARRAY[]::text[]) INTO v_k_arr
    FROM jsonb_array_elements_text(CASE WHEN jsonb_typeof(v_key) = 'array' THEN v_key ELSE '[]'::jsonb END) AS val;

    SELECT coalesce(array_agg(upper(trim(val))), ARRAY[]::text[]) INTO v_s_arr
    FROM jsonb_array_elements_text(CASE WHEN jsonb_typeof(p_stu_ans) = 'array' THEN p_stu_ans ELSE jsonb_build_array(p_stu_ans #>> '{}') END) AS val;

    SELECT count(*) INTO v_corr FROM unnest(v_s_arr) s WHERE s = ANY(v_k_arr);
    SELECT count(*) INTO v_wrong FROM unnest(v_s_arr) s WHERE NOT (s = ANY(v_k_arr));
    v_ok := (v_corr = coalesce(array_length(v_k_arr, 1), 0) AND v_wrong = 0);

    IF v_mode = 'FULL' THEN
      v_sc := CASE WHEN v_ok THEN v_w ELSE 0 END;
    ELSE
      v_sc := round((GREATEST(0::double precision, (v_corr - v_wrong)::double precision / GREATEST(1, coalesce(array_length(v_k_arr, 1), 1))) * v_w)::numeric, 2)::double precision;
    END IF;
    RETURN jsonb_build_object('score', v_sc, 'max', v_w, 'full', v_ok, 'empty', false, 'manual', false);
  END IF;

  IF v_t IN ('MENJODOHKAN', 'BENAR_SALAH') THEN
    FOR v_lbl, v_kv IN SELECT key, value FROM jsonb_each_text(CASE WHEN jsonb_typeof(v_key) = 'object' THEN v_key ELSE '{}'::jsonb END) LOOP
      v_tot := v_tot + 1;
      v_sv := coalesce(p_stu_ans->>v_lbl, '');
      IF lower(trim(v_sv)) = lower(trim(v_kv)) AND trim(v_kv) <> '' THEN
        v_corr := v_corr + 1;
      END IF;
    END LOOP;
    IF v_tot > 0 THEN
      v_sc := round(((v_corr::double precision / v_tot) * v_w)::numeric, 2)::double precision;
    END IF;
    RETURN jsonb_build_object('score', v_sc, 'max', v_w, 'full', (v_tot > 0 AND v_corr = v_tot), 'empty', false, 'manual', false);
  END IF;

  RETURN jsonb_build_object('score', 0, 'max', v_w, 'full', false, 'empty', true, 'manual', false);
END;
$$;


-- ============================================================================
-- 6. FUNGSI INTERNAL PENILAIAN & PENGUMPULAN UJIAN
-- ============================================================================

CREATE OR REPLACE FUNCTION public.cbt_submit_exam_internal(p_session JSONB, p_pid TEXT, p_is_auto BOOLEAN)
RETURNS JSONB LANGUAGE plpgsql SECURITY DEFINER SET search_path = public, extensions AS $$
DECLARE
  v_part public.exam_participants%ROWTYPE;
  v_exam public.exams%ROWTYPE;
  v_eq RECORD;
  v_snap JSONB;
  v_ans_map JSONB := '{}'::jsonb;
  v_ans_text TEXT;
  v_stu_ans JSONB;
  v_grade JSONB;
  v_tot_obt DOUBLE PRECISION := 0;
  v_tot_max DOUBLE PRECISION := 0;
  v_corr INT := 0;
  v_wrong INT := 0;
  v_unans INT := 0;
  v_final DOUBLE PRECISION := 0;
  v_passed TEXT;
  v_now TEXT := public.cbt_now_str();
  v_cid TEXT;
  v_res_id TEXT := public.cbt_gen_id('RES');
  v_res_obj JSONB;
  v_existing_res JSONB;
  v_sh_sc BOOLEAN;
  v_sh_di BOOLEAN;
BEGIN
  SELECT * INTO v_part FROM public.exam_participants WHERE "ParticipantID" = p_pid LIMIT 1;
  IF NOT FOUND THEN
    RETURN jsonb_build_object('success', false, 'message', 'Data peserta ujian tidak ditemukan.');
  END IF;

  IF v_part."Status" = 'SUBMITTED' THEN
    SELECT to_jsonb(r) INTO v_existing_res FROM public.results r WHERE r."ParticipantID" = p_pid LIMIT 1;
    RETURN jsonb_build_object('success', true, 'alreadySubmitted', true, 'result', v_existing_res);
  END IF;

  SELECT * INTO v_exam FROM public.exams WHERE "ExamID" = v_part."ExamID" LIMIT 1;
  IF NOT FOUND THEN
    RETURN jsonb_build_object('success', false, 'message', 'Data ujian tidak ditemukan.');
  END IF;

  IF NOT p_is_auto AND coalesce(p_session->>'Role', '') = 'SISWA' AND coalesce(v_exam."MinSubmitMinutes", 0) > 0 THEN
    IF ((coalesce(v_exam."DurationMinutes", 60) * 60) - GREATEST(0, floor(extract(epoch from (v_part."ServerDeadline" - NOW())))::int)) < (v_exam."MinSubmitMinutes" * 60) THEN
      RETURN jsonb_build_object('success', false, 'message', 'Belum dapat mengumpulkan ujian. Minimal waktu pengerjaan adalah ' || v_exam."MinSubmitMinutes" || ' menit.');
    END IF;
  END IF;

  -- Baca jawaban sementara ke variabel JSONB agar kompatibel dengan PgBouncer Supabase
  SELECT coalesce(jsonb_object_agg("QuestionID", "StudentAnswerJSON"), '{}'::jsonb)
  INTO v_ans_map
  FROM public.answers
  WHERE "ParticipantID" = p_pid;

  DELETE FROM public.answers WHERE "ParticipantID" = p_pid;

  FOR v_eq IN SELECT * FROM public.exam_questions WHERE "ExamID" = v_part."ExamID" ORDER BY "OrderNumber" ASC LOOP
    v_snap := v_eq."QuestionSnapshotJSON"::jsonb;
    v_ans_text := v_ans_map->>(v_snap->>'QuestionID');
    v_stu_ans := NULL;
    IF v_ans_text IS NOT NULL AND trim(v_ans_text) <> '' THEN
      BEGIN
        v_stu_ans := v_ans_text::jsonb;
      EXCEPTION WHEN OTHERS THEN
        v_stu_ans := to_jsonb(v_ans_text);
      END;
    END IF;

    v_grade := public.cbt_grade_question(v_snap, v_stu_ans);

    IF (v_grade->>'manual')::boolean THEN
      IF (v_grade->>'empty')::boolean THEN v_unans := v_unans + 1; END IF;
      INSERT INTO public.answers ("AnswerID", "ParticipantID", "ExamID", "StudentID", "QuestionID", "StudentAnswerJSON", "IsDoubt", "ScoreObtained", "MaxScore", "IsCorrect", "UpdatedAt")
      VALUES (public.cbt_gen_id('ANS'), p_pid, v_part."ExamID", v_part."StudentID", v_snap->>'QuestionID', coalesce(v_ans_text, ''), 'FALSE', 0, (v_grade->>'max')::double precision, 'MANUAL', v_now);
    ELSE
      v_tot_obt := v_tot_obt + (v_grade->>'score')::double precision;
      v_tot_max := v_tot_max + (v_grade->>'max')::double precision;
      IF (v_grade->>'empty')::boolean THEN v_unans := v_unans + 1;
      ELSIF (v_grade->>'full')::boolean THEN v_corr := v_corr + 1;
      ELSE v_wrong := v_wrong + 1; END IF;

      INSERT INTO public.answers ("AnswerID", "ParticipantID", "ExamID", "StudentID", "QuestionID", "StudentAnswerJSON", "IsDoubt", "ScoreObtained", "MaxScore", "IsCorrect", "UpdatedAt")
      VALUES (public.cbt_gen_id('ANS'), p_pid, v_part."ExamID", v_part."StudentID", v_snap->>'QuestionID', coalesce(v_ans_text, ''), 'FALSE', (v_grade->>'score')::double precision, (v_grade->>'max')::double precision, CASE WHEN (v_grade->>'full')::boolean THEN 'TRUE' ELSE 'FALSE' END, v_now);
    END IF;
  END LOOP;

  IF v_tot_max > 0 THEN
    v_final := round(((v_tot_obt / v_tot_max) * 100)::numeric, 2)::double precision;
  END IF;
  v_passed := CASE WHEN v_final >= coalesce(v_exam."KKM", 75) THEN 'TUNTAS' ELSE 'BELUM TUNTAS' END;

  UPDATE public.exam_participants SET "SubmitTime" = v_now, "Status" = 'SUBMITTED' WHERE "ParticipantID" = p_pid;

  SELECT "ClassID" INTO v_cid FROM public.students WHERE "StudentID" = v_part."StudentID" LIMIT 1;

  INSERT INTO public.results ("ResultID", "ParticipantID", "ExamID", "StudentID", "NIS", "StudentName", "ClassID", "ClassName", "TotalScoreObtained", "TotalMaxScore", "FinalGrade", "CorrectCount", "WrongCount", "UnansweredCount", "IsPassed", "SubmitTime")
  VALUES (v_res_id, p_pid, v_part."ExamID", v_part."StudentID", v_part."NIS", v_part."StudentName", coalesce(v_cid, ''), v_part."ClassName", round(v_tot_obt::numeric, 2)::double precision, round(v_tot_max::numeric, 2)::double precision, v_final, v_corr, v_wrong, v_unans, v_passed, v_now);

  SELECT to_jsonb(r) INTO v_res_obj FROM public.results r WHERE r."ResultID" = v_res_id LIMIT 1;
  v_sh_sc := public.cbt_is_true(v_exam."ShowScore");
  v_sh_di := public.cbt_is_true(v_exam."ShowDiscussion");

  INSERT INTO public.activity_logs ("LogID", "Timestamp", "UserID", "Username", "Role", "Action", "Details")
  VALUES (public.cbt_gen_id('LOG'), v_now, p_session->>'UserID', p_session->>'Username', p_session->>'Role', CASE WHEN p_is_auto THEN 'AUTO_SUBMIT_EXAM' ELSE 'SUBMIT_EXAM' END, v_exam."ExamTitle" || ' - Nilai: ' || v_final);

  RETURN jsonb_build_object(
    'success', true,
    'showScore', v_sh_sc,
    'showDiscussion', v_sh_di,
    'result', CASE WHEN v_sh_sc THEN v_res_obj ELSE jsonb_build_object('ExamTitle', v_exam."ExamTitle", 'SubmitTime', v_now, 'FinalGrade', 'Disembunyikan oleh Guru') END,
    'message', 'Ujian berhasil dikumpulkan!'
  );
END;
$$;

-- ============================================================================
-- 7. FUNGSI RPC UTAMA: cbt_api(p_action TEXT, p_args JSONB)
--    Menangani seluruh endpoint CBT Pro secara aman (SECURITY DEFINER)
-- ============================================================================

CREATE OR REPLACE FUNCTION public.cbt_api(p_action TEXT, p_args JSONB DEFAULT '[]'::jsonb)
RETURNS JSONB LANGUAGE plpgsql SECURITY DEFINER SET search_path = public, extensions AS $$
DECLARE
  v_token TEXT := coalesce(p_args->>0, '');
  v_arg1 JSONB := p_args->1;
  v_arg2 JSONB := p_args->2;
  v_session JSONB;
  v_now TEXT := public.cbt_now_str();
  v_res JSONB;

  -- Variabel kerja umum
  v_id TEXT;
  v_id2 TEXT;
  v_txt TEXT;
  v_txt2 TEXT;
  v_user public.users%ROWTYPE;
  v_stu public.students%ROWTYPE;
  v_exam public.exams%ROWTYPE;
  v_part public.exam_participants%ROWTYPE;
  v_r RECORD;
  v_elem JSONB;
  v_arr JSONB;
  v_obj JSONB;
  v_cnt INT;
  v_cnt2 INT;
  v_idx INT;
BEGIN
  -- ======================== 1. PUBLIC SETTINGS ========================
  IF p_action = 'getPublicSettings' THEN
    RETURN public.cbt_get_public_settings();

  -- ======================== 2. LOGIN & SESI ========================
  ELSIF p_action = 'loginUser' THEN
    v_arg1 := p_args->0;
    v_txt  := trim(coalesce(v_arg1->>'username', ''));
    v_txt2 := trim(coalesce(v_arg1->>'password', ''));
    IF v_txt = '' OR v_txt2 = '' THEN
      RETURN jsonb_build_object('success', false, 'message', 'Username/NIS dan Password wajib diisi.');
    END IF;

    DELETE FROM public.user_sessions WHERE expires_at <= NOW();

    SELECT * INTO v_user FROM public.users
    WHERE lower("Username") = lower(v_txt) AND upper("IsActive") <> 'FALSE' LIMIT 1;

    IF NOT FOUND THEN
      SELECT * INTO v_stu FROM public.students WHERE "NIS" = v_txt LIMIT 1;
      IF FOUND THEN
        SELECT * INTO v_user FROM public.users
        WHERE "RefID" = v_stu."StudentID" AND "Role" = 'SISWA' AND upper("IsActive") <> 'FALSE' LIMIT 1;
      END IF;
    END IF;

    IF v_user."UserID" IS NULL THEN
      RETURN jsonb_build_object('success', false, 'message', 'Akun tidak ditemukan atau tidak aktif.');
    END IF;

    IF v_user."PasswordHash" <> public.cbt_hash_password(v_txt2) THEN
      RETURN jsonb_build_object('success', false, 'message', 'Password yang Anda masukkan salah.');
    END IF;

    v_obj := jsonb_build_object('ClassID', '', 'ClassName', '', 'NIS', '');
    IF v_user."Role" = 'SISWA' THEN
      SELECT count(*) INTO v_cnt FROM public.user_sessions WHERE "UserID" = v_user."UserID" AND expires_at > NOW();
      IF v_cnt > 0 THEN
        RETURN jsonb_build_object('success', false, 'message', 'Akun Anda masih terkunci/aktif di perangkat atau browser lain. Hubungi Pengawas/Admin untuk Reset Login.');
      END IF;
      SELECT * INTO v_stu FROM public.students WHERE "StudentID" = v_user."RefID" LIMIT 1;
      IF FOUND THEN
        v_obj := jsonb_build_object('ClassID', v_stu."ClassID", 'ClassName', v_stu."ClassName", 'NIS', v_stu."NIS");
      END IF;
    END IF;

    IF v_user."Role" = 'GURU' THEN
      SELECT coalesce("SubjectIDs", '') INTO v_txt FROM public.teachers WHERE "TeacherID" = v_user."RefID" LIMIT 1;
      v_obj := v_obj || jsonb_build_object(
        'SubjectIDs', coalesce(v_txt, ''),
        'IsAdmin', (lower(v_user."Username") = 'admin' OR v_user."RefID" = 'TCH-ADMIN01' OR upper(trim(coalesce(v_txt, ''))) = 'ALL')
      );
    ELSE
      v_obj := v_obj || jsonb_build_object('SubjectIDs', '', 'IsAdmin', false);
    END IF;

    v_id := encode(gen_random_bytes(24), 'hex');
    v_session := jsonb_build_object(
      'token', v_id,
      'UserID', v_user."UserID",
      'Username', v_user."Username",
      'Role', v_user."Role",
      'RefID', v_user."RefID",
      'FullName', v_user."FullName",
      'IsAdmin', coalesce((v_obj->>'IsAdmin')::boolean, false),
      'SubjectIDs', coalesce(v_obj->>'SubjectIDs', ''),
      'ClassID', v_obj->>'ClassID',
      'ClassName', v_obj->>'ClassName',
      'NIS', v_obj->>'NIS',
      'loginAt', (extract(epoch from NOW()) * 1000)::bigint
    );

    INSERT INTO public.user_sessions (token, "UserID", "Role", session_json, expires_at)
    VALUES (v_id, v_user."UserID", v_user."Role", v_session, NOW() + INTERVAL '6 hours');

    INSERT INTO public.activity_logs ("LogID", "Timestamp", "UserID", "Username", "Role", "Action", "Details")
    VALUES (public.cbt_gen_id('LOG'), v_now, v_user."UserID", v_user."Username", v_user."Role", 'LOGIN', 'Login via Supabase');

    RETURN jsonb_build_object('success', true, 'session', v_session, 'settings', public.cbt_get_public_settings());

  ELSIF p_action = 'validateSessionToken' THEN
    BEGIN
      v_session := public.cbt_require_auth(v_token, ARRAY[]::text[]);
      RETURN jsonb_build_object('success', true, 'session', v_session, 'settings', public.cbt_get_public_settings());
    EXCEPTION WHEN OTHERS THEN
      RETURN jsonb_build_object('success', false, 'message', SQLERRM, 'settings', public.cbt_get_public_settings());
    END;

  ELSIF p_action = 'logoutUser' THEN
    DELETE FROM public.user_sessions WHERE token = v_token;
    RETURN jsonb_build_object('success', true);

  ELSIF p_action = 'resetStudentLogin' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['GURU']);
    v_id := coalesce(p_args->>1, '');
    SELECT * INTO v_user FROM public.users WHERE "RefID" = v_id AND "Role" = 'SISWA' LIMIT 1;
    IF NOT FOUND THEN
      RETURN jsonb_build_object('success', false, 'message', 'Akun login siswa tidak ditemukan.');
    END IF;
    DELETE FROM public.user_sessions WHERE "UserID" = v_user."UserID";
    INSERT INTO public.activity_logs ("LogID", "Timestamp", "UserID", "Username", "Role", "Action", "Details")
    VALUES (public.cbt_gen_id('LOG'), v_now, v_session->>'UserID', v_session->>'Username', v_session->>'Role', 'RESET_LOGIN', 'Reset login: ' || v_user."FullName");
    RETURN jsonb_build_object('success', true, 'message', 'Login siswa "' || v_user."FullName" || '" berhasil di-reset. Siswa kini dapat login kembali.');

  -- ======================== 3. SETTINGS & DASHBOARD GURU ========================
  ELSIF p_action = 'saveSchoolSettings' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['GURU']);
    PERFORM public.cbt_require_admin(v_session);
    INSERT INTO public.settings ("Key", "Value", "UpdatedAt") VALUES
      ('SCHOOL_NAME',    trim(coalesce(v_arg1->>'SCHOOL_NAME', '')), NOW()),
      ('SCHOOL_LOGO',    trim(coalesce(v_arg1->>'SCHOOL_LOGO', '')), NOW()),
      ('SCHOOL_ADDRESS', trim(coalesce(v_arg1->>'SCHOOL_ADDRESS', '')), NOW()),
      ('PRINCIPAL_NAME', trim(coalesce(v_arg1->>'PRINCIPAL_NAME', '')), NOW()),
      ('PRINCIPAL_NIP',  trim(coalesce(v_arg1->>'PRINCIPAL_NIP', '')), NOW()),
      ('ACADEMIC_YEAR',  trim(coalesce(v_arg1->>'ACADEMIC_YEAR', '')), NOW()),
      ('SEMESTER',       trim(coalesce(v_arg1->>'SEMESTER', 'Ganjil')), NOW()),
      ('TIMEZONE',       trim(coalesce(v_arg1->>'TIMEZONE', 'WIB')), NOW())
    ON CONFLICT ("Key") DO UPDATE SET "Value" = EXCLUDED."Value", "UpdatedAt" = NOW();
    RETURN jsonb_build_object('success', true, 'message', 'Identitas sekolah berhasil disimpan.', 'settings', public.cbt_get_public_settings());

  ELSIF p_action = 'getTeacherDashboardBundle' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['GURU']);
    DELETE FROM public.user_sessions WHERE expires_at <= NOW();

    RETURN jsonb_build_object(
      'success', true,
      'settings', public.cbt_get_public_settings(),
      'stats', jsonb_build_object(
        'totalTeachers',  (SELECT count(*) FROM public.teachers),
        'totalStudents',  (SELECT count(*) FROM public.students),
        'totalClasses',   (SELECT count(*) FROM public.classes),
        'totalSubjects',  (SELECT count(*) FROM public.subjects),
        'totalBanks',     (SELECT count(*) FROM public.question_banks),
        'totalQuestions', (SELECT count(*) FROM public.questions),
        'totalExams',     (SELECT count(*) FROM public.exams),
        'activeExams',    (SELECT count(*) FROM public.exams WHERE "Status" = 'Aktif')
      ),
      'teachers', CASE WHEN public.cbt_is_admin(v_session) THEN coalesce((SELECT jsonb_agg(to_jsonb(t) ORDER BY t."CreatedAt" ASC) FROM public.teachers t), '[]'::jsonb) ELSE '[]'::jsonb END,
      'students', CASE WHEN public.cbt_is_admin(v_session) THEN coalesce((
        SELECT jsonb_agg(
          to_jsonb(s) || jsonb_build_object(
            'IsLoggedIn', EXISTS(
              SELECT 1 FROM public.user_sessions us
              JOIN public.users u ON u."UserID" = us."UserID"
              WHERE u."RefID" = s."StudentID" AND u."Role" = 'SISWA' AND us.expires_at > NOW()
            )
          ) ORDER BY s."ClassName", s."FullName"
        ) FROM public.students s
      ), '[]'::jsonb) ELSE '[]'::jsonb END,
      'classes',  coalesce((SELECT jsonb_agg(to_jsonb(c) ORDER BY NULLIF(regexp_replace(c."GradeLevel", '\D', '', 'g'), '')::int NULLS LAST, c."ClassName") FROM public.classes c), '[]'::jsonb),
      'subjects', coalesce((SELECT jsonb_agg(to_jsonb(s) ORDER BY s."SubjectName") FROM public.subjects s WHERE public.cbt_is_admin(v_session) OR s."SubjectID" = ANY(public.cbt_allowed_subjects(v_session))), '[]'::jsonb),
      'banks',    coalesce((
        SELECT jsonb_agg(
          to_jsonb(b) || jsonb_build_object('QuestionCount', (SELECT count(*) FROM public.questions q WHERE q."BankID" = b."BankID"))
          ORDER BY b."CreatedAt" DESC
        ) FROM public.question_banks b
        WHERE public.cbt_is_admin(v_session) OR b."SubjectID" = ANY(public.cbt_allowed_subjects(v_session))
      ), '[]'::jsonb),
      'exams',    coalesce((
        SELECT jsonb_agg(
          to_jsonb(e) || jsonb_build_object('CompletedCount', (SELECT count(*) FROM public.results r WHERE r."ExamID" = e."ExamID"))
          ORDER BY e."CreatedAt" DESC
        ) FROM public.exams e
        WHERE public.cbt_is_admin(v_session) OR e."SubjectID" = ANY(public.cbt_allowed_subjects(v_session))
      ), '[]'::jsonb)
    );

  -- ======================== 4. CRUD GURU, MAPEL, KELAS, SISWA ========================
  ELSIF p_action = 'saveTeacher' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['GURU']);
    PERFORM public.cbt_require_admin(v_session);
    v_id := trim(coalesce(v_arg1->>'TeacherID', ''));
    v_txt := trim(coalesce(v_arg1->>'FullName', ''));
    v_txt2 := trim(coalesce(v_arg1->>'Username', ''));
    IF v_txt = '' OR v_txt2 = '' THEN
      RETURN jsonb_build_object('success', false, 'message', 'Nama lengkap dan username wajib diisi.');
    END IF;

    IF v_id <> '' THEN
      IF EXISTS(SELECT 1 FROM public.users WHERE lower("Username") = lower(v_txt2) AND "RefID" <> v_id) THEN
        RETURN jsonb_build_object('success', false, 'message', 'Username sudah digunakan pengguna lain.');
      END IF;
      UPDATE public.teachers SET "NIP" = coalesce(v_arg1->>'NIP',''), "FullName" = v_txt, "Username" = v_txt2,
        "SubjectIDs" = coalesce(v_arg1->>'SubjectIDs',''), "Phone" = coalesce(v_arg1->>'Phone','')
      WHERE "TeacherID" = v_id;

      IF trim(coalesce(v_arg1->>'Password', '')) <> '' THEN
        UPDATE public.users SET "Username" = v_txt2, "FullName" = v_txt, "PasswordHash" = public.cbt_hash_password(v_arg1->>'Password')
        WHERE "RefID" = v_id AND "Role" = 'GURU';
      ELSE
        UPDATE public.users SET "Username" = v_txt2, "FullName" = v_txt WHERE "RefID" = v_id AND "Role" = 'GURU';
      END IF;
      RETURN jsonb_build_object('success', true, 'message', 'Data guru berhasil diperbarui.');
    ELSE
      IF trim(coalesce(v_arg1->>'Password', '')) = '' THEN
        RETURN jsonb_build_object('success', false, 'message', 'Password wajib diisi untuk guru baru.');
      END IF;
      IF EXISTS(SELECT 1 FROM public.users WHERE lower("Username") = lower(v_txt2)) THEN
        RETURN jsonb_build_object('success', false, 'message', 'Username sudah digunakan.');
      END IF;
      v_id := public.cbt_gen_id('TCH');
      INSERT INTO public.teachers ("TeacherID","NIP","FullName","Username","SubjectIDs","Phone")
      VALUES (v_id, coalesce(v_arg1->>'NIP',''), v_txt, v_txt2, coalesce(v_arg1->>'SubjectIDs',''), coalesce(v_arg1->>'Phone',''));
      INSERT INTO public.users ("UserID","Username","PasswordHash","Role","RefID","FullName","IsActive")
      VALUES (public.cbt_gen_id('USR'), v_txt2, public.cbt_hash_password(v_arg1->>'Password'), 'GURU', v_id, v_txt, 'TRUE');
      RETURN jsonb_build_object('success', true, 'message', 'Data guru baru berhasil ditambahkan.');
    END IF;

  ELSIF p_action = 'deleteTeacher' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['GURU']);
    PERFORM public.cbt_require_admin(v_session);
    v_id := coalesce(p_args->>1, '');
    IF v_session->>'RefID' = v_id THEN
      RETURN jsonb_build_object('success', false, 'message', 'Tidak dapat menghapus akun sendiri.');
    END IF;
    DELETE FROM public.teachers WHERE "TeacherID" = v_id;
    DELETE FROM public.users WHERE "RefID" = v_id AND "Role" = 'GURU';
    RETURN jsonb_build_object('success', true, 'message', 'Data guru berhasil dihapus.');

  ELSIF p_action = 'saveSubject' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['GURU']);
    PERFORM public.cbt_require_admin(v_session);
    v_id := trim(coalesce(v_arg1->>'SubjectID', ''));
    v_txt := upper(trim(coalesce(v_arg1->>'SubjectCode', '')));
    v_txt2 := trim(coalesce(v_arg1->>'SubjectName', ''));
    IF v_txt = '' OR v_txt2 = '' THEN RETURN jsonb_build_object('success', false, 'message', 'Kode dan Nama Mapel wajib diisi.'); END IF;
    IF v_id <> '' THEN
      UPDATE public.subjects SET "SubjectCode" = v_txt, "SubjectName" = v_txt2 WHERE "SubjectID" = v_id;
      RETURN jsonb_build_object('success', true, 'message', 'Mata pelajaran berhasil diperbarui.');
    ELSE
      INSERT INTO public.subjects ("SubjectID","SubjectCode","SubjectName") VALUES (public.cbt_gen_id('SUB'), v_txt, v_txt2);
      RETURN jsonb_build_object('success', true, 'message', 'Mata pelajaran berhasil ditambahkan.');
    END IF;

  ELSIF p_action = 'deleteSubject' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['GURU']);
    PERFORM public.cbt_require_admin(v_session);
    DELETE FROM public.subjects WHERE "SubjectID" = coalesce(p_args->>1, '');
    RETURN jsonb_build_object('success', true, 'message', 'Mata pelajaran berhasil dihapus.');

  ELSIF p_action = 'saveClass' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['GURU']);
    PERFORM public.cbt_require_admin(v_session);
    v_id := trim(coalesce(v_arg1->>'ClassID', ''));
    v_txt := trim(coalesce(v_arg1->>'ClassName', ''));
    v_txt2 := trim(coalesce(v_arg1->>'GradeLevel', ''));
    IF v_txt = '' OR v_txt2 = '' THEN RETURN jsonb_build_object('success', false, 'message', 'Nama kelas dan tingkat wajib diisi.'); END IF;
    IF v_id <> '' THEN
      UPDATE public.classes SET "ClassName" = v_txt, "GradeLevel" = v_txt2 WHERE "ClassID" = v_id;
      RETURN jsonb_build_object('success', true, 'message', 'Data kelas berhasil diperbarui.');
    ELSE
      INSERT INTO public.classes ("ClassID","ClassName","GradeLevel") VALUES (public.cbt_gen_id('CLS'), v_txt, v_txt2);
      RETURN jsonb_build_object('success', true, 'message', 'Data kelas berhasil ditambahkan.');
    END IF;

  ELSIF p_action = 'deleteClass' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['GURU']);
    PERFORM public.cbt_require_admin(v_session);
    DELETE FROM public.classes WHERE "ClassID" = coalesce(p_args->>1, '');
    RETURN jsonb_build_object('success', true, 'message', 'Data kelas berhasil dihapus.');

  ELSIF p_action = 'saveStudent' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['GURU']);
    PERFORM public.cbt_require_admin(v_session);
    v_id := trim(coalesce(v_arg1->>'StudentID', ''));
    v_txt := trim(coalesce(v_arg1->>'NIS', ''));
    v_txt2 := trim(coalesce(v_arg1->>'FullName', ''));
    v_id2 := trim(coalesce(v_arg1->>'ClassID', ''));
    IF v_txt = '' OR v_txt2 = '' OR v_id2 = '' THEN
      RETURN jsonb_build_object('success', false, 'message', 'NIS, Nama Siswa, dan Kelas wajib diisi.');
    END IF;

    IF v_id <> '' THEN
      UPDATE public.students SET "NIS" = v_txt, "NISN" = coalesce(v_arg1->>'NISN',''), "FullName" = v_txt2,
        "ClassID" = v_id2, "ClassName" = coalesce((SELECT "ClassName" FROM public.classes WHERE "ClassID" = v_id2 LIMIT 1), ''),
        "Username" = coalesce(NULLIF(trim(v_arg1->>'Username'), ''), v_txt)
      WHERE "StudentID" = v_id;

      IF trim(coalesce(v_arg1->>'Password', '')) <> '' THEN
        UPDATE public.users SET "Username" = coalesce(NULLIF(trim(v_arg1->>'Username'), ''), v_txt),
          "FullName" = v_txt2, "PasswordHash" = public.cbt_hash_password(v_arg1->>'Password')
        WHERE "RefID" = v_id AND "Role" = 'SISWA';
      ELSE
        UPDATE public.users SET "Username" = coalesce(NULLIF(trim(v_arg1->>'Username'), ''), v_txt), "FullName" = v_txt2
        WHERE "RefID" = v_id AND "Role" = 'SISWA';
      END IF;
      RETURN jsonb_build_object('success', true, 'message', 'Data siswa berhasil diperbarui.');
    ELSE
      v_id := public.cbt_gen_id('STD');
      INSERT INTO public.students ("StudentID","NIS","NISN","FullName","ClassID","ClassName","Username")
      VALUES (v_id, v_txt, coalesce(v_arg1->>'NISN',''), v_txt2, v_id2,
        coalesce((SELECT "ClassName" FROM public.classes WHERE "ClassID" = v_id2 LIMIT 1), ''),
        coalesce(NULLIF(trim(v_arg1->>'Username'), ''), v_txt));
      INSERT INTO public.users ("UserID","Username","PasswordHash","Role","RefID","FullName","IsActive")
      VALUES (public.cbt_gen_id('USR'), coalesce(NULLIF(trim(v_arg1->>'Username'), ''), v_txt),
        public.cbt_hash_password(coalesce(NULLIF(trim(v_arg1->>'Password'), ''), v_txt)), 'SISWA', v_id, v_txt2, 'TRUE');
      RETURN jsonb_build_object('success', true, 'message', 'Siswa baru berhasil ditambahkan.');
    END IF;

  ELSIF p_action = 'deleteStudent' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['GURU']);
    PERFORM public.cbt_require_admin(v_session);
    v_id := coalesce(p_args->>1, '');
    DELETE FROM public.students WHERE "StudentID" = v_id;
    DELETE FROM public.users WHERE "RefID" = v_id AND "Role" = 'SISWA';
    RETURN jsonb_build_object('success', true, 'message', 'Data siswa berhasil dihapus.');

  ELSIF p_action = 'importStudentsBatch' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['GURU']);
    PERFORM public.cbt_require_admin(v_session);
    v_cnt := 0; v_cnt2 := 0;
    FOR v_elem IN SELECT * FROM jsonb_array_elements(coalesce(v_arg1, '[]'::jsonb)) LOOP
      v_txt  := trim(coalesce(v_elem->>'NIS', v_elem->>'nis', ''));
      v_txt2 := trim(coalesce(v_elem->>'Nama', v_elem->>'FullName', v_elem->>'nama', ''));
      v_id2  := trim(coalesce(v_elem->>'Kelas', v_elem->>'ClassName', v_elem->>'kelas', ''));
      IF v_txt = '' OR v_txt2 = '' OR v_id2 = '' THEN v_cnt2 := v_cnt2 + 1; CONTINUE; END IF;

      SELECT "ClassID" INTO v_id FROM public.classes WHERE lower("ClassName") = lower(v_id2) LIMIT 1;
      IF v_id IS NULL THEN
        v_id := public.cbt_gen_id('CLS');
        INSERT INTO public.classes ("ClassID","ClassName","GradeLevel")
        VALUES (v_id, v_id2, coalesce(NULLIF(substring(v_id2 from '\d+'), ''), '7'));
      END IF;

      BEGIN
        v_id2 := public.cbt_gen_id('STD');
        INSERT INTO public.students ("StudentID","NIS","NISN","FullName","ClassID","ClassName","Username")
        VALUES (v_id2, v_txt, trim(coalesce(v_elem->>'NISN', v_elem->>'nisn', '')), v_txt2, v_id,
          (SELECT "ClassName" FROM public.classes WHERE "ClassID" = v_id LIMIT 1),
          coalesce(NULLIF(trim(coalesce(v_elem->>'Username', v_elem->>'username', '')), ''), v_txt));

        INSERT INTO public.users ("UserID","Username","PasswordHash","Role","RefID","FullName","IsActive")
        VALUES (public.cbt_gen_id('USR'),
          coalesce(NULLIF(trim(coalesce(v_elem->>'Username', v_elem->>'username', '')), ''), v_txt),
          public.cbt_hash_password(coalesce(NULLIF(trim(coalesce(v_elem->>'Password', v_elem->>'password', '')), ''), v_txt)),
          'SISWA', v_id2, v_txt2, 'TRUE');
        v_cnt := v_cnt + 1;
      EXCEPTION WHEN OTHERS THEN
        v_cnt2 := v_cnt2 + 1;
      END;
    END LOOP;
    RETURN jsonb_build_object('success', true, 'importedCount', v_cnt, 'skippedCount', v_cnt2,
      'message', 'Berhasil mengimpor ' || v_cnt || ' siswa (' || v_cnt2 || ' duplikat/tidak lengkap dilewati).');

  -- ======================== 5. BANK SOAL & BUTIR SOAL ========================
  ELSIF p_action = 'saveQuestionBank' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['GURU']);
    v_id := trim(coalesce(v_arg1->>'BankID', ''));
    v_txt := trim(coalesce(v_arg1->>'BankTitle', ''));
    v_id2 := trim(coalesce(v_arg1->>'SubjectID', ''));
    IF v_txt = '' OR v_id2 = '' THEN RETURN jsonb_build_object('success', false, 'message', 'Judul Bank Soal dan Mapel wajib diisi.'); END IF;
    PERFORM public.cbt_assert_subject_allowed(v_session, v_id2);

    IF v_id <> '' THEN
      UPDATE public.question_banks SET
        "BankTitle" = v_txt,
        "TeacherID" = coalesce(NULLIF(trim(v_arg1->>'TeacherID'), ''), v_session->>'RefID'),
        "TeacherName" = coalesce((SELECT "FullName" FROM public.teachers WHERE "TeacherID" = coalesce(NULLIF(trim(v_arg1->>'TeacherID'), ''), v_session->>'RefID') LIMIT 1), v_session->>'FullName'),
        "SubjectID" = v_id2,
        "SubjectName" = coalesce((SELECT "SubjectName" FROM public.subjects WHERE "SubjectID" = v_id2 LIMIT 1), ''),
        "ClassLevel" = coalesce(v_arg1->>'ClassLevel', '7'),
        "Topic" = coalesce(v_arg1->>'Topic', ''),
        "LearningObjective" = coalesce(v_arg1->>'LearningObjective', '')
      WHERE "BankID" = v_id;
      RETURN jsonb_build_object('success', true, 'message', 'Bank soal berhasil diperbarui.');
    ELSE
      v_id := public.cbt_gen_id('BNK');
      INSERT INTO public.question_banks ("BankID","BankTitle","TeacherID","TeacherName","SubjectID","SubjectName","ClassLevel","Topic","LearningObjective")
      VALUES (v_id, v_txt,
        coalesce(NULLIF(trim(v_arg1->>'TeacherID'), ''), v_session->>'RefID'),
        coalesce((SELECT "FullName" FROM public.teachers WHERE "TeacherID" = coalesce(NULLIF(trim(v_arg1->>'TeacherID'), ''), v_session->>'RefID') LIMIT 1), v_session->>'FullName'),
        v_id2,
        coalesce((SELECT "SubjectName" FROM public.subjects WHERE "SubjectID" = v_id2 LIMIT 1), ''),
        coalesce(v_arg1->>'ClassLevel', '7'), coalesce(v_arg1->>'Topic', ''), coalesce(v_arg1->>'LearningObjective', ''));
      RETURN jsonb_build_object('success', true, 'BankID', v_id, 'message', 'Bank soal baru berhasil dibuat.');
    END IF;

  ELSIF p_action = 'deleteQuestionBank' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['GURU']);
    v_id := coalesce(p_args->>1, '');
    DELETE FROM public.question_options WHERE "QuestionID" IN (SELECT "QuestionID" FROM public.questions WHERE "BankID" = v_id);
    DELETE FROM public.questions WHERE "BankID" = v_id;
    DELETE FROM public.question_banks WHERE "BankID" = v_id;
    RETURN jsonb_build_object('success', true, 'message', 'Bank soal beserta seluruh soalnya berhasil dihapus.');

  ELSIF p_action = 'getQuestionsByFilter' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['GURU']);
    SELECT coalesce(jsonb_agg(
      to_jsonb(q) || jsonb_build_object(
        'BankTitle', coalesce(b."BankTitle", '-'),
        'SubjectName', coalesce(b."SubjectName", '-'),
        'ClassLevel', coalesce(b."ClassLevel", '-'),
        'Topic', coalesce(b."Topic", '-'),
        'AnswerKey', CASE WHEN q."AnswerKeyJSON" ~ '^[\[\{"].*' THEN q."AnswerKeyJSON"::jsonb ELSE to_jsonb(q."AnswerKeyJSON") END,
        'Options', coalesce((SELECT jsonb_agg(to_jsonb(o) ORDER BY o."OptionLabel") FROM public.question_options o WHERE o."QuestionID" = q."QuestionID"), '[]'::jsonb)
      ) ORDER BY q."CreatedAt" ASC
    ), '[]'::jsonb) INTO v_arr
    FROM public.questions q
    LEFT JOIN public.question_banks b ON b."BankID" = q."BankID"
    WHERE (public.cbt_is_admin(v_session) OR b."SubjectID" = ANY(public.cbt_allowed_subjects(v_session)))
      AND (coalesce(v_arg1->>'BankID', '') = '' OR q."BankID" = v_arg1->>'BankID')
      AND (coalesce(v_arg1->>'SubjectID', '') = '' OR b."SubjectID" = v_arg1->>'SubjectID')
      AND (coalesce(v_arg1->>'ClassLevel', '') = '' OR b."ClassLevel" = v_arg1->>'ClassLevel')
      AND (coalesce(v_arg1->>'QuestionType', '') = '' OR q."QuestionType" = v_arg1->>'QuestionType')
      AND (coalesce(v_arg1->>'Topic', '') = '' OR lower(coalesce(b."Topic", '')) LIKE '%' || lower(v_arg1->>'Topic') || '%');
    RETURN jsonb_build_object('success', true, 'questions', v_arr);

  ELSIF p_action = 'saveQuestionItem' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['GURU']);
    v_id   := trim(coalesce(v_arg1->>'QuestionID', ''));
    v_id2  := trim(coalesce(v_arg1->>'BankID', ''));
    v_txt  := trim(coalesce(v_arg1->>'QuestionType', ''));
    v_txt2 := trim(coalesce(v_arg1->>'QuestionText', ''));
    IF v_id2 = '' OR v_txt = '' OR v_txt2 = '' THEN
      RETURN jsonb_build_object('success', false, 'message', 'Bank Soal, Jenis Soal, dan Teks Soal wajib diisi.');
    END IF;

    v_arr := coalesce(v_arg1->'Options', '[]'::jsonb);
    v_obj := 'null'::jsonb;

    IF v_txt = 'PG' THEN
      SELECT to_jsonb(upper(trim(coalesce(el->>'OptionLabel', '')))) INTO v_obj
      FROM jsonb_array_elements(v_arr) el WHERE public.cbt_is_true(el->>'IsCorrect') LIMIT 1;
      IF v_obj IS NULL THEN RETURN jsonb_build_object('success', false, 'message', 'Pilih 1 kunci jawaban benar untuk soal PG.'); END IF;
    ELSIF v_txt = 'PGK' THEN
      SELECT coalesce(jsonb_agg(upper(trim(el->>'OptionLabel'))), '[]'::jsonb) INTO v_obj
      FROM jsonb_array_elements(v_arr) el WHERE public.cbt_is_true(el->>'IsCorrect');
      IF jsonb_array_length(v_obj) = 0 THEN RETURN jsonb_build_object('success', false, 'message', 'Pilih minimal 1 kunci benar untuk PGK.'); END IF;
    ELSIF v_txt = 'MENJODOHKAN' THEN
      SELECT coalesce(jsonb_object_agg(coalesce(el->>'OptionLabel', '1'), coalesce(el->>'PairText', '')), '{}'::jsonb) INTO v_obj
      FROM jsonb_array_elements(v_arr) el;
    ELSIF v_txt = 'BENAR_SALAH' THEN
      SELECT coalesce(jsonb_object_agg(
        coalesce(el->>'OptionLabel', '1'),
        CASE WHEN upper(coalesce(el->>'PairText', '')) IN ('SALAH','S','FALSE') THEN 'SALAH' ELSE 'BENAR' END
      ), '{}'::jsonb) INTO v_obj FROM jsonb_array_elements(v_arr) el;
    ELSIF v_txt = 'ESSAY' THEN
      v_obj := to_jsonb('KOREKSI_MANUAL'::text);
      v_arr := '[]'::jsonb;
    END IF;

    IF v_id <> '' THEN
      UPDATE public.questions SET "BankID" = v_id2, "QuestionType" = v_txt, "QuestionText" = v_txt2,
        "QuestionImageURL" = coalesce(v_arg1->>'QuestionImageURL', ''),
        "Difficulty" = coalesce(v_arg1->>'Difficulty', 'Sedang'),
        "Weight" = coalesce((v_arg1->>'Weight')::double precision, 1),
        "AnswerKeyJSON" = v_obj::text,
        "ScoringMode" = coalesce(v_arg1->>'ScoringMode', 'PARTIAL'),
        "Discussion" = coalesce(v_arg1->>'Discussion', ''),
        "UpdatedAt" = NOW()
      WHERE "QuestionID" = v_id;
      DELETE FROM public.question_options WHERE "QuestionID" = v_id;
    ELSE
      v_id := public.cbt_gen_id('QST');
      INSERT INTO public.questions ("QuestionID","BankID","QuestionType","QuestionText","QuestionImageURL","Difficulty","Weight","AnswerKeyJSON","ScoringMode","Discussion")
      VALUES (v_id, v_id2, v_txt, v_txt2, coalesce(v_arg1->>'QuestionImageURL', ''),
        coalesce(v_arg1->>'Difficulty', 'Sedang'), coalesce((v_arg1->>'Weight')::double precision, 1),
        v_obj::text, coalesce(v_arg1->>'ScoringMode', 'PARTIAL'), coalesce(v_arg1->>'Discussion', ''));
    END IF;

    v_idx := 0;
    FOR v_elem IN SELECT * FROM jsonb_array_elements(v_arr) LOOP
      v_idx := v_idx + 1;
      INSERT INTO public.question_options ("OptionID","QuestionID","OptionLabel","OptionText","OptionImageURL","PairText","IsCorrect")
      VALUES (
        public.cbt_gen_id('OPT'), v_id,
        coalesce(NULLIF(trim(v_elem->>'OptionLabel'), ''), CASE WHEN v_txt IN ('PG','PGK') THEN chr(64 + v_idx) ELSE v_idx::text END),
        coalesce(v_elem->>'OptionText', ''),
        coalesce(v_elem->>'OptionImageURL', ''),
        coalesce(v_elem->>'PairText', ''),
        CASE WHEN public.cbt_is_true(v_elem->>'IsCorrect') THEN 'TRUE' ELSE 'FALSE' END
      );
    END LOOP;
    RETURN jsonb_build_object('success', true, 'QuestionID', v_id, 'message', 'Butir soal berhasil disimpan.');

  ELSIF p_action = 'deleteQuestionItem' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['GURU']);
    v_id := coalesce(p_args->>1, '');
    DELETE FROM public.question_options WHERE "QuestionID" = v_id;
    DELETE FROM public.questions WHERE "QuestionID" = v_id;
    RETURN jsonb_build_object('success', true, 'message', 'Butir soal berhasil dihapus.');

  ELSIF p_action = 'moveQuestionToBank' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['GURU']);
    UPDATE public.questions SET "BankID" = coalesce(p_args->>2, ''), "UpdatedAt" = NOW() WHERE "QuestionID" = coalesce(p_args->>1, '');
    RETURN jsonb_build_object('success', true, 'message', 'Soal berhasil dipindahkan ke bank soal tujuan.');

  ELSIF p_action = 'commitWordImportQuestions' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['GURU']);
    v_id2 := coalesce(p_args->>1, '');
    v_cnt := 0;
    FOR v_elem IN SELECT * FROM jsonb_array_elements(coalesce(v_arg2, '[]'::jsonb)) LOOP
      v_res := public.cbt_api('saveQuestionItem', jsonb_build_array(v_token, v_elem || jsonb_build_object('BankID', v_id2)));
      IF (v_res->>'success')::boolean THEN v_cnt := v_cnt + 1; END IF;
    END LOOP;
    RETURN jsonb_build_object('success', true, 'savedCount', v_cnt, 'message', 'Berhasil mengimpor ' || v_cnt || ' butir soal ke Bank Soal!');

  -- ======================== 6. MANAJEMEN UJIAN ========================
  ELSIF p_action = 'saveExam' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['GURU']);
    v_id := trim(coalesce(v_arg1->>'ExamID', ''));
    v_id2 := trim(coalesce(v_arg1->>'BankID', ''));
    IF trim(coalesce(v_arg1->>'ExamTitle','')) = '' OR v_id2 = '' THEN
      RETURN jsonb_build_object('success', false, 'message', 'Nama Ujian dan Bank Soal wajib diisi.');
    END IF;

    -- Ambil daftar soal bank
    v_res := public.cbt_api('getQuestionsByFilter', jsonb_build_array(v_token, jsonb_build_object('BankID', v_id2)));
    v_arr := coalesce(v_res->'questions', '[]'::jsonb);
    IF jsonb_array_length(v_arr) = 0 THEN
      RETURN jsonb_build_object('success', false, 'message', 'Bank soal yang dipilih masih kosong.');
    END IF;

    IF coalesce(v_arg1->>'SelectionMethod', 'RANDOM') = 'MANUAL' THEN
      SELECT coalesce(jsonb_agg(el), '[]'::jsonb) INTO v_arr
      FROM jsonb_array_elements(v_arr) el
      WHERE (el->>'QuestionID') IN (SELECT value FROM jsonb_array_elements_text(coalesce(v_arg1->'SelectedQuestionIDs', '[]'::jsonb)));
    ELSE
      SELECT coalesce(jsonb_agg(el), '[]'::jsonb) INTO v_arr FROM (
        SELECT el FROM jsonb_array_elements(v_arr) el ORDER BY random() LIMIT GREATEST(1, coalesce((v_arg1->>'QuestionCount')::int, 20))
      ) sub;
    END IF;

    v_txt := CASE WHEN jsonb_typeof(v_arg1->'ClassIDs') = 'array'
      THEN (SELECT string_agg(val, ',') FROM jsonb_array_elements_text(v_arg1->'ClassIDs') val)
      ELSE coalesce(v_arg1->>'ClassIDs', '') END;

    IF v_id <> '' THEN
      UPDATE public.exams SET
        "ExamTitle" = trim(v_arg1->>'ExamTitle'),
        "SubjectID" = v_arg1->>'SubjectID',
        "SubjectName" = coalesce((SELECT "SubjectName" FROM public.subjects WHERE "SubjectID" = v_arg1->>'SubjectID' LIMIT 1), ''),
        "ClassIDs" = v_txt,
        "ExamDate" = v_arg1->>'ExamDate',
        "StartTime" = left(v_arg1->>'StartTime', 5),
        "EndTime" = left(v_arg1->>'EndTime', 5),
        "DurationMinutes" = coalesce((v_arg1->>'DurationMinutes')::int, 60),
        "QuestionCount" = jsonb_array_length(v_arr),
        "BankID" = v_id2,
        "SelectionMethod" = coalesce(v_arg1->>'SelectionMethod', 'RANDOM'),
        "RandomizeQuestions" = CASE WHEN public.cbt_is_true(v_arg1->>'RandomizeQuestions') THEN 'TRUE' ELSE 'FALSE' END,
        "RandomizeOptions"   = CASE WHEN public.cbt_is_true(v_arg1->>'RandomizeOptions') THEN 'TRUE' ELSE 'FALSE' END,
        "MaxAttempts" = coalesce((v_arg1->>'MaxAttempts')::int, 1),
        "MaxCheatViolations" = GREATEST(0, coalesce((v_arg1->>'MaxCheatViolations')::int, 0)),
        "MinSubmitMinutes" = GREATEST(0, coalesce((v_arg1->>'MinSubmitMinutes')::int, 0)),
        "Token" = upper(trim(coalesce(v_arg1->>'Token', ''))),
        "ShowScore"      = CASE WHEN public.cbt_is_true(v_arg1->>'ShowScore') THEN 'TRUE' ELSE 'FALSE' END,
        "ShowDiscussion" = CASE WHEN public.cbt_is_true(v_arg1->>'ShowDiscussion') THEN 'TRUE' ELSE 'FALSE' END,
        "KKM" = coalesce((v_arg1->>'KKM')::double precision, 75),
        "Status" = coalesce(v_arg1->>'Status', 'Draft')
      WHERE "ExamID" = v_id;
      DELETE FROM public.exam_questions WHERE "ExamID" = v_id;
    ELSE
      v_id := public.cbt_gen_id('EXM');
      PERFORM public.cbt_assert_subject_allowed(v_session, v_arg1->>'SubjectID');
      INSERT INTO public.exams ("ExamID","ExamTitle","SubjectID","SubjectName","ClassIDs","TeacherID","TeacherName","ExamDate","StartTime","EndTime","DurationMinutes","QuestionCount","BankID","SelectionMethod","RandomizeQuestions","RandomizeOptions","MaxAttempts","MaxCheatViolations","MinSubmitMinutes","Token","ShowScore","ShowDiscussion","KKM","Status")
      VALUES (v_id, trim(v_arg1->>'ExamTitle'), v_arg1->>'SubjectID',
        coalesce((SELECT "SubjectName" FROM public.subjects WHERE "SubjectID" = v_arg1->>'SubjectID' LIMIT 1), ''),
        v_txt, v_session->>'RefID', v_session->>'FullName',
        v_arg1->>'ExamDate', left(v_arg1->>'StartTime', 5), left(v_arg1->>'EndTime', 5),
        coalesce((v_arg1->>'DurationMinutes')::int, 60), jsonb_array_length(v_arr), v_id2,
        coalesce(v_arg1->>'SelectionMethod', 'RANDOM'),
        CASE WHEN public.cbt_is_true(v_arg1->>'RandomizeQuestions') THEN 'TRUE' ELSE 'FALSE' END,
        CASE WHEN public.cbt_is_true(v_arg1->>'RandomizeOptions') THEN 'TRUE' ELSE 'FALSE' END,
        coalesce((v_arg1->>'MaxAttempts')::int, 1), GREATEST(0, coalesce((v_arg1->>'MaxCheatViolations')::int, 0)), GREATEST(0, coalesce((v_arg1->>'MinSubmitMinutes')::int, 0)), upper(trim(coalesce(v_arg1->>'Token', ''))),
        CASE WHEN public.cbt_is_true(v_arg1->>'ShowScore') THEN 'TRUE' ELSE 'FALSE' END,
        CASE WHEN public.cbt_is_true(v_arg1->>'ShowDiscussion') THEN 'TRUE' ELSE 'FALSE' END,
        coalesce((v_arg1->>'KKM')::double precision, 75), coalesce(v_arg1->>'Status', 'Draft'));
    END IF;

    v_idx := 0;
    FOR v_elem IN SELECT * FROM jsonb_array_elements(v_arr) LOOP
      v_idx := v_idx + 1;
      INSERT INTO public.exam_questions ("ExamQuestionID","ExamID","QuestionID","OrderNumber","QuestionSnapshotJSON")
      VALUES (public.cbt_gen_id('EXQ'), v_id, v_elem->>'QuestionID', v_idx, v_elem::text);
    END LOOP;
    RETURN jsonb_build_object('success', true, 'ExamID', v_id, 'message', 'Jadwal ujian berhasil disimpan (' || v_idx || ' soal).');

  ELSIF p_action = 'getExamSelectedQuestionIds' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['GURU']);
    RETURN jsonb_build_object('success', true, 'questionIds', coalesce((SELECT jsonb_agg("QuestionID") FROM public.exam_questions WHERE "ExamID" = coalesce(p_args->>1, '')), '[]'::jsonb));

  ELSIF p_action = 'deleteExam' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['GURU']);
    v_id := coalesce(p_args->>1, '');
    DELETE FROM public.exam_questions WHERE "ExamID" = v_id;
    DELETE FROM public.exams WHERE "ExamID" = v_id;
    RETURN jsonb_build_object('success', true, 'message', 'Data ujian berhasil dihapus.');

  -- ======================== 7. DASHBOARD & UJIAN SISWA ========================
  ELSIF p_action = 'getStudentDashboardBundle' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['SISWA']);
    v_arr := '[]'::jsonb;
    FOR v_exam IN SELECT * FROM public.exams WHERE "Status" <> 'Draft' ORDER BY "ExamDate" DESC LOOP
      IF NOT (v_session->>'ClassID' = ANY(string_to_array(v_exam."ClassIDs", ',')) OR 'ALL' = ANY(string_to_array(v_exam."ClassIDs", ','))) THEN
        CONTINUE;
      END IF;
      v_obj := public.cbt_check_exam_open(v_exam);
      SELECT count(*) INTO v_cnt FROM public.exam_participants WHERE "ExamID" = v_exam."ExamID" AND "StudentID" = v_session->>'RefID' AND "Status" = 'SUBMITTED';
      SELECT count(*) INTO v_cnt2 FROM public.exam_participants WHERE "ExamID" = v_exam."ExamID" AND "StudentID" = v_session->>'RefID' AND "Status" = 'IN_PROGRESS';

      v_arr := v_arr || jsonb_build_object(
        'ExamID', v_exam."ExamID", 'ExamTitle', v_exam."ExamTitle", 'SubjectName', v_exam."SubjectName",
        'ExamDate', v_exam."ExamDate", 'StartTime', v_exam."StartTime", 'EndTime', v_exam."EndTime",
        'DurationMinutes', v_exam."DurationMinutes", 'QuestionCount', v_exam."QuestionCount",
        'MaxAttempts', v_exam."MaxAttempts", 'AttemptsUsed', v_cnt,
        'HasToken', trim(coalesce(v_exam."Token", '')) <> '', 'Status', v_exam."Status",
        'IsScheduleOpen', (v_obj->>'open')::boolean, 'ScheduleMessage', v_obj->>'reason',
        'HasActiveAttempt', (v_cnt2 > 0)
      );
    END LOOP;

    RETURN jsonb_build_object(
      'success', true,
      'settings', public.cbt_get_public_settings(),
      'student', jsonb_build_object('StudentID', v_session->>'RefID', 'FullName', v_session->>'FullName', 'NIS', v_session->>'NIS', 'ClassName', v_session->>'ClassName'),
      'availableExams', v_arr,
      'history', coalesce((
        SELECT jsonb_agg(jsonb_build_object(
          'ResultID', r."ResultID", 'ParticipantID', r."ParticipantID", 'ExamID', r."ExamID",
          'ExamTitle', coalesce(e."ExamTitle", 'Ujian'), 'SubjectName', coalesce(e."SubjectName", '-'),
          'SubmitTime', r."SubmitTime",
          'ShowScore', public.cbt_is_true(e."ShowScore"),
          'ShowDiscussion', public.cbt_is_true(e."ShowDiscussion"),
          'FinalGrade', CASE WHEN public.cbt_is_true(e."ShowScore") THEN to_jsonb(r."FinalGrade") ELSE to_jsonb('Disembunyikan'::text) END,
          'CorrectCount', CASE WHEN public.cbt_is_true(e."ShowScore") THEN to_jsonb(r."CorrectCount") ELSE to_jsonb('-'::text) END,
          'WrongCount', CASE WHEN public.cbt_is_true(e."ShowScore") THEN to_jsonb(r."WrongCount") ELSE to_jsonb('-'::text) END,
          'IsPassed', CASE WHEN public.cbt_is_true(e."ShowScore") THEN r."IsPassed" ELSE '-' END
        ) ORDER BY r."SubmitTime" DESC)
        FROM public.results r LEFT JOIN public.exams e ON e."ExamID" = r."ExamID"
        WHERE r."StudentID" = v_session->>'RefID'
      ), '[]'::jsonb)
    );

  ELSIF p_action = 'startOrResumeExam' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['SISWA']);
    v_id := coalesce(p_args->>1, '');
    v_txt := upper(trim(coalesce(p_args->>2, '')));

    SELECT * INTO v_exam FROM public.exams WHERE "ExamID" = v_id LIMIT 1;
    IF NOT FOUND THEN RETURN jsonb_build_object('success', false, 'message', 'Data ujian tidak ditemukan.'); END IF;

    SELECT * INTO v_part FROM public.exam_participants
    WHERE "ExamID" = v_id AND "StudentID" = v_session->>'RefID' AND "Status" = 'IN_PROGRESS' LIMIT 1;

    IF NOT FOUND THEN
      v_obj := public.cbt_check_exam_open(v_exam);
      IF NOT (v_obj->>'open')::boolean THEN
        RETURN jsonb_build_object('success', false, 'message', v_obj->>'reason');
      END IF;
      SELECT count(*) INTO v_cnt FROM public.exam_participants WHERE "ExamID" = v_id AND "StudentID" = v_session->>'RefID' AND "Status" = 'SUBMITTED';
      IF v_cnt >= coalesce(v_exam."MaxAttempts", 1) THEN
        RETURN jsonb_build_object('success', false, 'message', 'Batas maksimal percobaan ujian telah habis.');
      END IF;
      IF trim(coalesce(v_exam."Token", '')) <> '' AND upper(trim(v_exam."Token")) <> v_txt THEN
        RETURN jsonb_build_object('success', false, 'message', 'Token ujian tidak sesuai.');
      END IF;

      -- Acak soal jika RandomizeQuestions = TRUE
      IF public.cbt_is_true(v_exam."RandomizeQuestions") THEN
        SELECT coalesce(jsonb_agg("QuestionID"), '[]'::jsonb) INTO v_arr FROM (
          SELECT "QuestionID" FROM public.exam_questions WHERE "ExamID" = v_id ORDER BY random()
        ) sq;
      ELSE
        SELECT coalesce(jsonb_agg("QuestionID" ORDER BY "OrderNumber"), '[]'::jsonb) INTO v_arr
        FROM public.exam_questions WHERE "ExamID" = v_id;
      END IF;

      -- Acak opsi per soal jika RandomizeOptions = TRUE
      v_obj := '{}'::jsonb;
      FOR v_r IN SELECT "QuestionID", "QuestionSnapshotJSON"::jsonb AS snap FROM public.exam_questions WHERE "ExamID" = v_id LOOP
        IF (v_r.snap->>'QuestionType') IN ('PG', 'PGK') THEN
          IF public.cbt_is_true(v_exam."RandomizeOptions") THEN
            v_obj := jsonb_set(v_obj, ARRAY[v_r."QuestionID"], coalesce((
              SELECT jsonb_agg(lbl) FROM (SELECT el->>'OptionLabel' AS lbl FROM jsonb_array_elements(coalesce(v_r.snap->'Options', '[]'::jsonb)) el ORDER BY random()) s
            ), '[]'::jsonb));
          ELSE
            v_obj := jsonb_set(v_obj, ARRAY[v_r."QuestionID"], coalesce((
              SELECT jsonb_agg(el->>'OptionLabel') FROM jsonb_array_elements(coalesce(v_r.snap->'Options', '[]'::jsonb)) el
            ), '[]'::jsonb));
          END IF;
        ELSIF (v_r.snap->>'QuestionType') = 'MENJODOHKAN' THEN
          v_obj := jsonb_set(v_obj, ARRAY[v_r."QuestionID"], coalesce((
            SELECT jsonb_agg(pt) FROM (SELECT el->>'PairText' AS pt FROM jsonb_array_elements(coalesce(v_r.snap->'Options', '[]'::jsonb)) el ORDER BY random()) s
          ), '[]'::jsonb));
        END IF;
      END LOOP;

      v_id2 := public.cbt_gen_id('PRT');
      INSERT INTO public.exam_participants ("ParticipantID","ExamID","StudentID","NIS","StudentName","ClassName","AttemptNumber","StartTime","ServerDeadline","Status","QuestionOrderJSON","OptionOrderJSON")
      VALUES (v_id2, v_id, v_session->>'RefID', v_session->>'NIS', v_session->>'FullName', v_session->>'ClassName',
        v_cnt + 1, v_now, NOW() + make_interval(mins => coalesce(v_exam."DurationMinutes", 60)), 'IN_PROGRESS', v_arr::text, v_obj::text)
      RETURNING * INTO v_part;
    END IF;

    v_cnt := GREATEST(0, floor(extract(epoch from (v_part."ServerDeadline" - NOW())))::int);
    IF v_cnt <= 0 THEN
      v_res := public.cbt_submit_exam_internal(v_session, v_part."ParticipantID", true);
      RETURN jsonb_build_object('success', false, 'autoSubmitted', true, 'message', 'Waktu pengerjaan telah habis dan jawaban dikumpulkan otomatis.', 'submitResult', v_res);
    END IF;

    -- Bangun soal tersanitasi (TANPA AnswerKey & TANPA Discussion)
    v_arr := '[]'::jsonb;
    v_idx := 0;
    FOR v_txt IN SELECT val FROM jsonb_array_elements_text(v_part."QuestionOrderJSON"::jsonb) val LOOP
      v_idx := v_idx + 1;
      SELECT "QuestionSnapshotJSON"::jsonb INTO v_obj FROM public.exam_questions WHERE "ExamID" = v_id AND "QuestionID" = v_txt LIMIT 1;
      IF v_obj IS NULL THEN CONTINUE; END IF;

      v_res := '[]'::jsonb;
      IF (v_obj->>'QuestionType') IN ('PG', 'PGK') THEN
        SELECT coalesce(jsonb_agg(jsonb_build_object(
          'OptionLabel', opt->>'OptionLabel',
          'OptionText', coalesce(opt->>'OptionText', ''),
          'OptionImageURL', coalesce(opt->>'OptionImageURL', '')
        )), '[]'::jsonb) INTO v_res
        FROM jsonb_array_elements_text(coalesce((v_part."OptionOrderJSON"::jsonb)->v_txt, '[]'::jsonb)) WITH ORDINALITY AS ord(lbl, pos)
        JOIN jsonb_array_elements(coalesce(v_obj->'Options', '[]'::jsonb)) opt ON (opt->>'OptionLabel') = ord.lbl;
      ELSIF (v_obj->>'QuestionType') IN ('MENJODOHKAN', 'BENAR_SALAH') THEN
        SELECT coalesce(jsonb_agg(jsonb_build_object(
          'OptionLabel', opt->>'OptionLabel',
          'OptionText', coalesce(opt->>'OptionText', ''),
          'OptionImageURL', coalesce(opt->>'OptionImageURL', '')
        )), '[]'::jsonb) INTO v_res
        FROM jsonb_array_elements(coalesce(v_obj->'Options', '[]'::jsonb)) opt;
      END IF;

      v_arr := v_arr || jsonb_build_object(
        'Number', v_idx,
        'QuestionID', v_obj->>'QuestionID',
        'QuestionType', v_obj->>'QuestionType',
        'QuestionText', coalesce(v_obj->>'QuestionText', ''),
        'QuestionImageURL', coalesce(v_obj->>'QuestionImageURL', ''),
        'Options', v_res,
        'MatchingChoices', CASE WHEN (v_obj->>'QuestionType') = 'MENJODOHKAN' THEN coalesce((v_part."OptionOrderJSON"::jsonb)->v_txt, '[]'::jsonb) ELSE '[]'::jsonb END
      );
    END LOOP;

    RETURN jsonb_build_object(
      'success', true,
      'participantId', v_part."ParticipantID",
      'exam', jsonb_build_object('ExamID', v_exam."ExamID", 'ExamTitle', v_exam."ExamTitle", 'SubjectName', v_exam."SubjectName", 'DurationMinutes', v_exam."DurationMinutes", 'QuestionCount', jsonb_array_length(v_arr), 'MaxCheatViolations', coalesce(v_exam."MaxCheatViolations", 0), 'MinSubmitMinutes', coalesce(v_exam."MinSubmitMinutes", 0)),
      'student', jsonb_build_object('FullName', v_session->>'FullName', 'NIS', v_session->>'NIS', 'ClassName', v_session->>'ClassName'),
      'remainingSeconds', v_cnt,
      'questions', v_arr,
      'savedAnswers', coalesce((
        SELECT jsonb_object_agg(a."QuestionID", jsonb_build_object(
          'answer', CASE WHEN trim(coalesce(a."StudentAnswerJSON", '')) <> '' THEN a."StudentAnswerJSON"::jsonb ELSE 'null'::jsonb END,
          'isDoubt', public.cbt_is_true(a."IsDoubt")
        )) FROM public.answers a WHERE a."ParticipantID" = v_part."ParticipantID"
      ), '{}'::jsonb)
    );

  ELSIF p_action = 'saveStudentAnswer' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['SISWA']);
    v_id := trim(coalesce(v_arg1->>'participantId', ''));
    v_id2 := trim(coalesce(v_arg1->>'questionId', ''));
    SELECT * INTO v_part FROM public.exam_participants WHERE "ParticipantID" = v_id AND "StudentID" = v_session->>'RefID' LIMIT 1;
    IF NOT FOUND THEN RETURN jsonb_build_object('success', false, 'message', 'Sesi peserta tidak ditemukan.'); END IF;
    IF v_part."Status" <> 'IN_PROGRESS' THEN RETURN jsonb_build_object('success', false, 'code', 'EXAM_CLOSED', 'message', 'Ujian sudah dikumpulkan.'); END IF;
    IF NOW() > v_part."ServerDeadline" + INTERVAL '30 seconds' THEN RETURN jsonb_build_object('success', false, 'code', 'TIME_EXPIRED', 'message', 'Waktu habis.'); END IF;

    UPDATE public.answers SET "StudentAnswerJSON" = coalesce((v_arg1->'answer')::text, 'null'),
      "IsDoubt" = CASE WHEN public.cbt_is_true(v_arg1->>'isDoubt') THEN 'TRUE' ELSE 'FALSE' END,
      "UpdatedAt" = v_now
    WHERE "ParticipantID" = v_id AND "QuestionID" = v_id2;

    IF NOT FOUND THEN
      INSERT INTO public.answers ("AnswerID","ParticipantID","ExamID","StudentID","QuestionID","StudentAnswerJSON","IsDoubt","UpdatedAt")
      VALUES (public.cbt_gen_id('ANS'), v_id, v_part."ExamID", v_session->>'RefID', v_id2,
        coalesce((v_arg1->'answer')::text, 'null'),
        CASE WHEN public.cbt_is_true(v_arg1->>'isDoubt') THEN 'TRUE' ELSE 'FALSE' END, v_now);
    END IF;
    RETURN jsonb_build_object('success', true, 'remainingSeconds', GREATEST(0, floor(extract(epoch from (v_part."ServerDeadline" - NOW())))::int));

  ELSIF p_action = 'submitStudentExam' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['SISWA', 'GURU']);
    RETURN public.cbt_submit_exam_internal(v_session, coalesce(p_args->>1, ''), public.cbt_is_true(p_args->>2));

  -- ======================== 8. LAPORAN, ANALISIS, MONITORING, ESSAY ========================
  ELSIF p_action = 'getParticipantResultDetail' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['GURU', 'SISWA']);
    v_id := coalesce(p_args->>1, '');
    SELECT to_jsonb(r) INTO v_obj FROM public.results r WHERE r."ParticipantID" = v_id LIMIT 1;
    IF v_obj IS NULL THEN RETURN jsonb_build_object('success', false, 'message', 'Hasil ujian tidak ditemukan.'); END IF;
    SELECT * INTO v_exam FROM public.exams WHERE "ExamID" = v_obj->>'ExamID' LIMIT 1;
    IF v_session->>'Role' = 'SISWA' AND (v_obj->>'StudentID' <> v_session->>'RefID' OR NOT public.cbt_is_true(v_exam."ShowScore")) THEN
      RETURN jsonb_build_object('success', false, 'message', 'Akses ditolak atau nilai belum dipublikasikan.');
    END IF;

    v_arr := coalesce((
      SELECT jsonb_agg(jsonb_build_object(
        'Number', eq."OrderNumber",
        'QuestionID', (eq."QuestionSnapshotJSON"::jsonb)->>'QuestionID',
        'QuestionType', (eq."QuestionSnapshotJSON"::jsonb)->>'QuestionType',
        'QuestionText', (eq."QuestionSnapshotJSON"::jsonb)->>'QuestionText',
        'QuestionImageURL', coalesce((eq."QuestionSnapshotJSON"::jsonb)->>'QuestionImageURL', ''),
        'StudentAnswer', CASE WHEN trim(coalesce(a."StudentAnswerJSON", '')) <> '' THEN a."StudentAnswerJSON"::jsonb ELSE to_jsonb('-'::text) END,
        'AnswerKey', CASE WHEN (v_session->>'Role' = 'GURU' OR public.cbt_is_true(v_exam."ShowDiscussion")) THEN (eq."QuestionSnapshotJSON"::jsonb)->'AnswerKey' ELSE to_jsonb('Disembunyikan'::text) END,
        'ScoreObtained', coalesce(a."ScoreObtained", 0),
        'MaxScore', coalesce(a."MaxScore", ((eq."QuestionSnapshotJSON"::jsonb)->>'Weight')::double precision, 1),
        'IsCorrect', public.cbt_is_true(a."IsCorrect"),
        'Discussion', CASE WHEN (v_session->>'Role' = 'GURU' OR public.cbt_is_true(v_exam."ShowDiscussion")) THEN coalesce(NULLIF((eq."QuestionSnapshotJSON"::jsonb)->>'Discussion', ''), '-') ELSE 'Pembahasan disembunyikan.' END
      ) ORDER BY eq."OrderNumber")
      FROM public.exam_questions eq
      LEFT JOIN public.answers a ON a."ParticipantID" = v_id AND a."QuestionID" = eq."QuestionID"
      WHERE eq."ExamID" = v_exam."ExamID"
    ), '[]'::jsonb);

    RETURN jsonb_build_object('success', true, 'exam', to_jsonb(v_exam), 'summary', v_obj, 'details', v_arr);

  ELSIF p_action = 'calculateExamItemAnalysis' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['GURU']);
    v_id := coalesce(p_args->>1, '');
    SELECT * INTO v_exam FROM public.exams WHERE "ExamID" = v_id LIMIT 1;
    IF NOT FOUND THEN RETURN jsonb_build_object('success', false, 'message', 'Data ujian tidak ditemukan.'); END IF;

    SELECT count(*) INTO v_cnt FROM public.results WHERE "ExamID" = v_id;
    IF v_cnt = 0 THEN RETURN jsonb_build_object('success', false, 'message', 'Belum ada peserta yang menyelesaikan ujian ini.'); END IF;

    v_cnt2 := GREATEST(1, round(v_cnt * 0.27)::int);

    WITH ranked AS (
      SELECT *, row_number() OVER (ORDER BY "FinalGrade" DESC) AS rn FROM public.results WHERE "ExamID" = v_id
    ),
    upper_g AS (SELECT "ParticipantID" FROM ranked WHERE rn <= v_cnt2),
    lower_g AS (SELECT "ParticipantID" FROM ranked WHERE rn > v_cnt - v_cnt2),
    eq_data AS (
      SELECT eq."OrderNumber", eq."QuestionID", eq."QuestionSnapshotJSON"::jsonb AS snap
      FROM public.exam_questions eq WHERE eq."ExamID" = v_id ORDER BY eq."OrderNumber"
    ),
    item_calc AS (
      SELECT
        ed."OrderNumber" AS qno,
        ed."QuestionID" AS qid,
        ed.snap->>'QuestionType' AS qtype,
        ed.snap->>'QuestionText' AS qtext,
        ed.snap->'AnswerKey' AS akey,
        coalesce((ed.snap->>'Weight')::double precision, 1) AS mw,
        count(*) FILTER (WHERE public.cbt_is_true(a."IsCorrect")) AS b_cnt,
        coalesce(avg(CASE WHEN coalesce((ed.snap->>'Weight')::double precision, 1) > 0 THEN coalesce(a."ScoreObtained", 0) / coalesce((ed.snap->>'Weight')::double precision, 1) ELSE 0 END), 0) AS avg_prop,
        coalesce(sum(CASE WHEN a."ParticipantID" IN (SELECT "ParticipantID" FROM upper_g) THEN (CASE WHEN (ed.snap->>'QuestionType') = 'PG' THEN (CASE WHEN public.cbt_is_true(a."IsCorrect") THEN 1.0 ELSE 0.0 END) ELSE coalesce(a."ScoreObtained",0)/GREATEST(1.0, coalesce((ed.snap->>'Weight')::double precision,1)) END) ELSE 0 END) / v_cnt2, 0) AS pa,
        coalesce(sum(CASE WHEN a."ParticipantID" IN (SELECT "ParticipantID" FROM lower_g) THEN (CASE WHEN (ed.snap->>'QuestionType') = 'PG' THEN (CASE WHEN public.cbt_is_true(a."IsCorrect") THEN 1.0 ELSE 0.0 END) ELSE coalesce(a."ScoreObtained",0)/GREATEST(1.0, coalesce((ed.snap->>'Weight')::double precision,1)) END) ELSE 0 END) / v_cnt2, 0) AS pb
      FROM eq_data ed
      LEFT JOIN public.answers a ON a."ExamID" = v_id AND a."QuestionID" = ed."QuestionID"
      GROUP BY ed."OrderNumber", ed."QuestionID", ed.snap
    )
    SELECT coalesce(jsonb_agg(jsonb_build_object(
      'QuestionNumber', ic.qno,
      'QuestionType', ic.qtype,
      'QuestionText', ic.qtext,
      'AnswerKey', ic.akey,
      'TotalParticipants', v_cnt,
      'FullCorrectCount', ic.b_cnt,
      'DifficultyIndexP', round((CASE WHEN ic.qtype = 'PG' THEN ic.b_cnt::double precision / v_cnt ELSE ic.avg_prop END)::numeric, 3)::double precision,
      'DifficultyCategory', CASE WHEN ic.qtype = 'ESSAY' THEN 'Manual' WHEN (CASE WHEN ic.qtype = 'PG' THEN ic.b_cnt::double precision / v_cnt ELSE ic.avg_prop END) > 0.70 THEN 'Mudah' WHEN (CASE WHEN ic.qtype = 'PG' THEN ic.b_cnt::double precision / v_cnt ELSE ic.avg_prop END) < 0.30 THEN 'Sukar' ELSE 'Sedang' END,
      'DiscIndexD', round((ic.pa - ic.pb)::numeric, 3)::double precision,
      'DiscCategory', CASE WHEN ic.qtype = 'ESSAY' THEN 'Manual' WHEN (ic.pa - ic.pb) >= 0.40 THEN 'Sangat Baik' WHEN (ic.pa - ic.pb) >= 0.30 THEN 'Baik' WHEN (ic.pa - ic.pb) >= 0.20 THEN 'Cukup' ELSE 'Kurang' END,
      'OptionDistribution', '{}'::jsonb,
      'InactiveDistractors', '-',
      'Recommendation', CASE WHEN ic.qtype = 'ESSAY' THEN 'Koreksi Manual' WHEN (ic.pa - ic.pb) < 0 THEN 'Dibuang' WHEN (ic.pa - ic.pb) < 0.20 THEN 'Direvisi' ELSE 'Dipertahankan' END,
      'AnalysisNote', CASE WHEN ic.qtype = 'ESSAY' THEN 'Soal Essay tidak diperiksa otomatis. Gunakan menu Lihat Jawaban Essay.' ELSE 'Analisis butir kelompok atas-bawah 27%.' END
    ) ORDER BY ic.qno), '[]'::jsonb) INTO v_arr FROM item_calc ic;

    RETURN jsonb_build_object(
      'success', true,
      'exam', to_jsonb(v_exam),
      'items', v_arr,
      'participantResults', coalesce((SELECT jsonb_agg(to_jsonb(r) ORDER BY r."FinalGrade" DESC) FROM public.results r WHERE r."ExamID" = v_id), '[]'::jsonb),
      'summaryStats', jsonb_build_object(
        'totalParticipants', v_cnt,
        'upperLowerGroupSize', v_cnt2,
        'averageGrade', (SELECT round(avg("FinalGrade")::numeric, 2) FROM public.results WHERE "ExamID" = v_id),
        'highestGrade', (SELECT max("FinalGrade") FROM public.results WHERE "ExamID" = v_id),
        'lowestGrade',  (SELECT min("FinalGrade") FROM public.results WHERE "ExamID" = v_id),
        'passedCount',  (SELECT count(*) FROM public.results WHERE "ExamID" = v_id AND "IsPassed" = 'TUNTAS'),
        'failedCount',  (SELECT count(*) FROM public.results WHERE "ExamID" = v_id AND "IsPassed" <> 'TUNTAS'),
        'passPercentage', (SELECT round((count(*) FILTER (WHERE "IsPassed" = 'TUNTAS')::numeric / GREATEST(1, count(*))) * 100, 1) FROM public.results WHERE "ExamID" = v_id),
        'gradeDistribution', jsonb_build_object(
          '0 - 40',   (SELECT count(*) FROM public.results WHERE "ExamID" = v_id AND "FinalGrade" <= 40),
          '41 - 60',  (SELECT count(*) FROM public.results WHERE "ExamID" = v_id AND "FinalGrade" > 40 AND "FinalGrade" <= 60),
          '61 - 74',  (SELECT count(*) FROM public.results WHERE "ExamID" = v_id AND "FinalGrade" > 60 AND "FinalGrade" < 75),
          '75 - 85',  (SELECT count(*) FROM public.results WHERE "ExamID" = v_id AND "FinalGrade" >= 75 AND "FinalGrade" <= 85),
          '86 - 100', (SELECT count(*) FROM public.results WHERE "ExamID" = v_id AND "FinalGrade" > 85)
        ),
        'retainedCount',  (SELECT count(*) FROM jsonb_array_elements(v_arr) el WHERE el->>'Recommendation' = 'Dipertahankan'),
        'revisedCount',   (SELECT count(*) FROM jsonb_array_elements(v_arr) el WHERE el->>'Recommendation' = 'Direvisi'),
        'discardedCount', (SELECT count(*) FROM jsonb_array_elements(v_arr) el WHERE el->>'Recommendation' = 'Dibuang')
      )
    );

  ELSIF p_action = 'getAnalysisBySubject' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['GURU']);
    v_id := coalesce(p_args->>1, '');
    RETURN jsonb_build_object('success', true, 'examsSummary', coalesce((
      SELECT jsonb_agg(jsonb_build_object(
        'ExamID', e."ExamID", 'ExamTitle', e."ExamTitle", 'SubjectName', e."SubjectName", 'ExamDate', e."ExamDate",
        'ParticipantCount', (SELECT count(*) FROM public.results r WHERE r."ExamID" = e."ExamID"),
        'AverageGrade', coalesce((SELECT round(avg("FinalGrade")::numeric, 2) FROM public.results r WHERE r."ExamID" = e."ExamID"), 0),
        'PassPercentage', coalesce((SELECT round((count(*) FILTER (WHERE "IsPassed" = 'TUNTAS')::numeric / GREATEST(1, count(*))) * 100, 1) FROM public.results r WHERE r."ExamID" = e."ExamID"), 0)
      )) FROM public.exams e WHERE v_id = '' OR e."SubjectID" = v_id
    ), '[]'::jsonb));

  ELSIF p_action = 'recordCheatViolation' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['SISWA']);
    INSERT INTO public.cheat_logs ("LogID","Timestamp","ExamID","ParticipantID","StudentID","NIS","StudentName","ClassName","ViolationType","ViolationCount")
    VALUES (public.cbt_gen_id('CHT'), v_now, coalesce(v_arg1->>'examId',''), coalesce(v_arg1->>'participantId',''),
      v_session->>'RefID', v_session->>'NIS', v_session->>'FullName', v_session->>'ClassName',
      coalesce(v_arg1->>'violationType','PINDAH_TAB'), coalesce((v_arg1->>'count')::int, 1));
    RETURN jsonb_build_object('success', true);

  ELSIF p_action = 'getExamMonitoringData' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['GURU']);
    v_id := coalesce(p_args->>1, '');
    RETURN jsonb_build_object('success', true, 'monitoring', coalesce((
      SELECT jsonb_agg(
        to_jsonb(p) || jsonb_build_object(
          'ExamTitle', coalesce(e."ExamTitle", '-'),
          'IsLoggedIn', EXISTS(
            SELECT 1 FROM public.user_sessions us JOIN public.users u ON u."UserID" = us."UserID"
            WHERE u."RefID" = p."StudentID" AND u."Role" = 'SISWA' AND us.expires_at > NOW()
          ),
          'CheatCount', (SELECT count(*) FROM public.cheat_logs c WHERE c."ParticipantID" = p."ParticipantID"),
          'LastCheatTime', coalesce((SELECT max("Timestamp") FROM public.cheat_logs c WHERE c."ParticipantID" = p."ParticipantID"), '-'),
          'CheatDetails', coalesce((SELECT jsonb_agg(c."Timestamp" || ' — ' || c."ViolationType" ORDER BY c."Timestamp") FROM public.cheat_logs c WHERE c."ParticipantID" = p."ParticipantID"), '[]'::jsonb)
        ) ORDER BY p."StartTime" DESC
      )
      FROM public.exam_participants p
      LEFT JOIN public.exams e ON e."ExamID" = p."ExamID"
      WHERE (v_id = '' OR p."ExamID" = v_id) AND (public.cbt_is_admin(v_session) OR e."SubjectID" = ANY(public.cbt_allowed_subjects(v_session)))
    ), '[]'::jsonb));

  ELSIF p_action = 'getExamEssayAnswers' THEN
    v_session := public.cbt_require_auth(v_token, ARRAY['GURU']);
    v_id := coalesce(p_args->>1, '');
    SELECT * INTO v_exam FROM public.exams WHERE "ExamID" = v_id LIMIT 1;
    IF NOT FOUND THEN RETURN jsonb_build_object('success', false, 'message', 'Ujian tidak ditemukan.'); END IF;

    SELECT coalesce(jsonb_agg(jsonb_build_object(
      'OrderNumber', eq."OrderNumber",
      'QuestionID', eq."QuestionID",
      'QuestionText', (eq."QuestionSnapshotJSON"::jsonb)->>'QuestionText',
      'Weight', coalesce(((eq."QuestionSnapshotJSON"::jsonb)->>'Weight')::double precision, 1)
    ) ORDER BY eq."OrderNumber"), '[]'::jsonb) INTO v_arr
    FROM public.exam_questions eq
    WHERE eq."ExamID" = v_id AND ((eq."QuestionSnapshotJSON"::jsonb)->>'QuestionType') = 'ESSAY';

    IF jsonb_array_length(v_arr) = 0 THEN
      RETURN jsonb_build_object('success', false, 'message', 'Ujian ini tidak memiliki soal bertipe Essay.');
    END IF;

    RETURN jsonb_build_object(
      'success', true,
      'exam', jsonb_build_object('ExamID', v_exam."ExamID", 'ExamTitle', v_exam."ExamTitle", 'SubjectName', v_exam."SubjectName"),
      'essayQuestions', v_arr,
      'rows', coalesce((
        SELECT jsonb_agg(jsonb_build_object(
          'ParticipantID', p."ParticipantID", 'NIS', p."NIS", 'StudentName', p."StudentName",
          'ClassName', p."ClassName", 'SubmitTime', p."SubmitTime",
          'QuestionNumber', (q->>'OrderNumber')::int, 'QuestionID', q->>'QuestionID',
          'QuestionText', q->>'QuestionText', 'Weight', (q->>'Weight')::double precision,
          'StudentAnswer', coalesce(NULLIF(trim(CASE WHEN trim(coalesce(a."StudentAnswerJSON",'')) <> '' THEN (a."StudentAnswerJSON"::jsonb #>> '{}') ELSE '' END), ''), '(Tidak Dijawab)')
        ) ORDER BY p."ClassName", p."StudentName", (q->>'OrderNumber')::int)
        FROM public.exam_participants p
        CROSS JOIN jsonb_array_elements(v_arr) q
        LEFT JOIN public.answers a ON a."ParticipantID" = p."ParticipantID" AND a."QuestionID" = (q->>'QuestionID')
        WHERE p."ExamID" = v_id AND p."Status" = 'SUBMITTED'
      ), '[]'::jsonb)
    );

  ELSE
    RETURN jsonb_build_object('success', false, 'message', 'Action tidak dikenali: ' || coalesce(p_action, 'NULL'));
  END IF;
EXCEPTION WHEN OTHERS THEN
  RETURN jsonb_build_object('success', false, 'message', SQLERRM);
END;
$$;

-- Izinkan browser (anon & authenticated) memanggil fungsi RPC cbt_api
GRANT EXECUTE ON FUNCTION public.cbt_api(TEXT, JSONB) TO anon, authenticated;
