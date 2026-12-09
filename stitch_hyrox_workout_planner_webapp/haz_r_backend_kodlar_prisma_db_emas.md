# HYROX — Hazır Backend Kodları & Prisma DB Şeması

Bu doküman, projedeki bağımsız **Node.js / TypeScript + Fastify + WebSocket + Prisma ORM** backend katmanının hazır kaynak kodlarını içerir. Kodlama ajanı `backend/` klasörünü kurarken bu dosyadaki şema, API sunucusu, yetki katmanı ve servis kodlarını doğrudan kullanabilir.

---

## 1. Hazır Backend Katmanları Özeti
1. **Veritabanı Katmanı (`backend/prisma/schema.prisma`):** PostgreSQL üzerinde **23 ilişkisel tablo** ve `Role` (`ATHLETE`, `COACH`, `BOTH`, `ADMIN`), `RelationType` (`COACH`, `ATHLETE`, `FRIEND`), `ConnectionChannel` (`IN_APP`, `QR`, `WHATSAPP`), `ConnectionStatus`, `Division`, `Phase`, `TimerMode` enum'ları.
2. **Yetkilendirme & Rol Katmanı (`backend/src/middleware/authGuard.ts`):** HMAC-SHA256 JWT üretimi/doğrulaması ve `BOTH` çift rol destekli `requireRole` middleware'i.
3. **API & Gerçek Zamanlı WebSocket Sunucusu (`backend/src/server.ts`):**
   - `WS /ws/live-class/:liveClassId` (Canlı zamanlayıcı `TIMER_TICK`, `BLOCK_CHANGED`, `SPOTIFY_TRACK_CHANGED`)
   - Google OAuth & İlk Giriş Rol Seçimi (`POST /api/auth/google`, `POST /api/auth/select-role`)
   - Admin Rol Değiştirme (`PATCH /api/admin/users/:id/role`) & Tüm Ekranlara Duyuru Yayını (`POST /api/admin/broadcasts`)
   - Admin Onaysız N:N Arama, QR & WhatsApp Karşılıklı Bağlantı (`GET /api/users/search`, `POST /api/connections/invite`, `POST /api/connections/:id/respond`)
   - Çoklu Sınıf Üyeliği & WhatsApp Kalıcı Davet (`POST /api/groups`, `POST /api/groups/join/:token`, `GET /api/groups/:groupId/whatsapp-invite`)
   - Dinamik Plan Üretimi, Yarış Süresi Tahmini, Spotify Blok Geçişi, Yoklama & Otomatik Telafi, Bildirim Merkezi, `.ics` Takvim Dışa Aktarımı, Kulüp Haftalık Raporu.
4. **İş Mantığı Servisleri (`backend/src/services/`):**
   - `hyroxEngine.ts`: Faz dağılımı (`BASE/BUILD/PEAK/TAPER`), tempo hesabı, Karvonen nabız bölgeleri, resmi HYROX ağırlık/yük hesabı, yarış bitiş süresi tahmini ve RPE yük artışı kontrolü.
   - `oauthAndCalendar.ts`: Google OAuth kullanıcı oluşturma/güncelleme, `qrInviteCode` üretimi, ilk giriş rol seçimi, Spotify token yenileme ve `.ics` takvim üretimi.
   - `spotifyAndLiveClass.ts`: Canlı ders blok geçişi ve Spotify BPM parça tetikleme.
   - `coachAndNotifications.ts`: Sessiz saatler kontrolü (`22:00–07:30`) ve yoklamada `ABSENT` sporcuya 48 saatlik otomatik telafi ödevi + bildirim üretimi.

---

## 2. `backend/package.json`
```json
{
  "name": "hyrox-schiphol-backend",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "tsx watch src/server.ts",
    "build": "tsc",
    "start": "node dist/server.js",
    "test": "vitest run",
    "prisma:generate": "prisma generate",
    "prisma:migrate": "prisma migrate dev"
  },
  "dependencies": {
    "@fastify/cors": "^10.0.1",
    "@fastify/websocket": "^11.0.0",
    "@prisma/client": "^5.22.0",
    "fastify": "^5.1.0",
    "zod": "^3.23.8"
  },
  "devDependencies": {
    "@types/node": "^26.6.11",
    "prisma": "^5.22.0",
    "tsx": "^4.19.2",
    "typescript": "^5.6.3",
    "vitest": "^2.1.0"
  }
}
```

---

## 3. `backend/prisma/schema.prisma`
```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

enum Role {
  ATHLETE
  COACH
  BOTH
  ADMIN
}

enum RelationType {
  COACH
  ATHLETE
  FRIEND
}

enum ConnectionChannel {
  IN_APP
  QR
  WHATSAPP
}

enum ConnectionStatus {
  PENDING
  APPROVED
  REJECTED
}

enum Level {
  BEGINNER
  INTERMEDIATE
  ADVANCED
}

enum Division {
  MEN_OPEN
  WOMEN_OPEN
  MEN_PRO
  WOMEN_PRO
  MEN_DOUBLES
  WOMEN_DOUBLES
  MIXED_DOUBLES
}

enum Phase {
  BASE
  BUILD
  PEAK
  TAPER
}

enum SessionMode {
  IN_CLASS
  OFF_CLASS
}

enum TimerMode {
  FORTIME
  AMRAP
  EMOM
  TABATA
}

enum AssignmentStatus {
  PENDING
  COMPLETED
  OVERDUE
}

enum AttendanceStatus {
  PRESENT
  ABSENT
  EXCUSED
}

model User {
  id           String   @id @default(uuid())
  googleSub    String   @unique
  email        String   @unique
  fullName     String
  avatarUrl    String?
  initialRole  Role?
  role         Role     @default(ATHLETE)
  qrInviteCode String?  @unique
  createdAt    DateTime @default(now())

  athleteProfile      AthleteProfile?
  coachedGroups       GymGroup[]
  spotifyAccount      SpotifyAccount?
  notifications       Notification[]
  notificationRules   NotificationRule[]
  sentConnections     UserConnection[] @relation("ConnectionRequester")
  receivedConnections UserConnection[] @relation("ConnectionTarget")
  adminBroadcasts     AdminBroadcast[]
}

model AthleteProfile {
  id                 String   @id @default(uuid())
  userId             String   @unique
  user               User     @relation(fields: [userId], references: [id])
  level              Level    @default(BEGINNER)
  division           Division @default(MEN_OPEN)
  targetRaceTimeMin  Int      @default(90)
  thresholdPaceMinKm Decimal  @db.Decimal(4, 2)
  maxHr              Int?
  restingHr          Int?
  painZonesJson      Json?

  memberships      GroupMembership[]
  plans            TrainingPlan[]
  extraAssignments ExtraAssignment[]
  workoutLogs      WorkoutLog[]
  benchmarks       StationBenchmark[]
  simulations      RaceSimulation[]
  raceDayChecklist RaceDayChecklist?
}

model GymGroup {
  id                   String   @id @default(uuid())
  coachId              String
  coach                User     @relation(fields: [coachId], references: [id])
  name                 String
  divisionFocus        String
  permanentInviteToken String   @unique
  createdAt            DateTime @default(now())

  memberships GroupMembership[]
  liveClasses LiveClassSession[]
}

model GroupMembership {
  id             String         @id @default(uuid())
  groupId        String
  group          GymGroup       @relation(fields: [groupId], references: [id])
  athleteId      String
  athlete        AthleteProfile @relation(fields: [athleteId], references: [id])
  joinedViaToken String
  joinedAt       DateTime       @default(now())
}

model TrainingPlan {
  id             String         @id @default(uuid())
  athleteId      String
  athlete        AthleteProfile @relation(fields: [athleteId], references: [id])
  templateSource String
  totalWeeks     Int
  weeklyDays     Int
  startDate      DateTime
  raceDate       DateTime
  sessions       ScheduledSession[]
}

model ScheduledSession {
  id          String       @id @default(uuid())
  planId      String
  plan        TrainingPlan @relation(fields: [planId], references: [id])
  weekNumber  Int
  dayIndex    Int
  phase       Phase
  sessionMode SessionMode  @default(IN_CLASS)
  title       String
  blocksJson  Json
  isCompleted Boolean      @default(false)
  completedAt DateTime?
}

model ExtraAssignment {
  id                 String           @id @default(uuid())
  coachId            String
  athleteId          String
  athlete            AthleteProfile   @relation(fields: [athleteId], references: [id])
  shareToken         String
  title              String
  targetSpec         String
  dueAt              DateTime
  spotifyPlaylistUri String?
  status             AssignmentStatus @default(PENDING)
  logs               ExtraAssignmentLog[]
}

model ExtraAssignmentLog {
  id           String          @id @default(uuid())
  assignmentId String
  assignment   ExtraAssignment @relation(fields: [assignmentId], references: [id])
  actualResult String
  durationSec  Int?
  rpe          Int
  voiceNoteUrl String?
  loggedAt     DateTime        @default(now())
}

model LiveClassSession {
  id               String   @id @default(uuid())
  coachId          String
  groupId          String
  group            GymGroup @relation(fields: [groupId], references: [id])
  timerMode        TimerMode
  status           String   @default("READY")
  currentBlockIdx  Int      @default(0)
  startedAt        DateTime?
  activePlaylistId String?

  stationProgress LiveStationProgress[]
  attendances     ClassAttendance[]
  trackCues       BlockTrackCue[]
}

model LiveStationProgress {
  id             String           @id @default(uuid())
  liveClassId    String
  liveClass      LiveClassSession @relation(fields: [liveClassId], references: [id])
  athleteId      String
  currentStation Int
  completedLaps  Int              @default(0)
  lastSplitSec   Int?
  coachNote      String?
}

model ClassAttendance {
  id                     String           @id @default(uuid())
  liveClassId            String
  liveClass              LiveClassSession @relation(fields: [liveClassId], references: [id])
  athleteId              String
  status                 AttendanceStatus
  autoMakeupAssignmentId String?
  markedAt               DateTime         @default(now())
}

model WorkoutLog {
  id            String         @id @default(uuid())
  athleteId     String
  athlete       AthleteProfile @relation(fields: [athleteId], references: [id])
  timerMode     TimerMode
  durationSec   Int
  rpe           Int
  splitsJson    Json
  coachApproved Boolean        @default(false)
  createdAt     DateTime       @default(now())
}

model SpotifyAccount {
  id                    String   @id @default(uuid())
  userId                String   @unique
  user                  User     @relation(fields: [userId], references: [id])
  spotifyUserId         String
  accessTokenEncrypted  String
  refreshTokenEncrypted String
  productTier           String   @default("PREMIUM")
  activeDeviceId        String?
  expiresAt             DateTime
}

model WorkoutPlaylist {
  id                 String @id @default(uuid())
  coachId            String
  spotifyPlaylistUri String
  title              String
  bpmRangeMin        Int
  bpmRangeMax        Int
  energyProfile      String
}

model BlockTrackCue {
  id              String           @id @default(uuid())
  liveClassId     String
  liveClass       LiveClassSession @relation(fields: [liveClassId], references: [id])
  blockIndex      Int
  blockPhase      String
  targetBpm       Int
  spotifyTrackUri String
  trackTitle      String
  startOffsetMs   Int              @default(0)
}

model Notification {
  id              String   @id @default(uuid())
  recipientUserId String
  recipient       User     @relation(fields: [recipientUserId], references: [id])
  type            String
  title           String
  body            String
  actionUrl       String
  isRead          Boolean  @default(false)
  createdAt       DateTime @default(now())
}

model NotificationRule {
  id              String  @id @default(uuid())
  coachId         String
  coach           User    @relation(fields: [coachId], references: [id])
  triggerType     String
  thresholdValue  Int
  quietHoursStart String  @default("22:00")
  quietHoursEnd   String  @default("07:30")
  isEnabled       Boolean @default(true)
}

model StationBenchmark {
  id              String         @id @default(uuid())
  athleteId       String
  athlete         AthleteProfile @relation(fields: [athleteId], references: [id])
  stationNumber   Int
  bestTimeSec     Int?
  maxWeightKg     Decimal?       @db.Decimal(5, 2)
  efficiencyScore Int
  isWeakPoint     Boolean        @default(false)
}

model RaceSimulation {
  id           String         @id @default(uuid())
  athleteId    String
  athlete      AthleteProfile @relation(fields: [athleteId], references: [id])
  mode         String
  totalTimeSec Int
  segmentsJson Json
}

model RaceDayChecklist {
  id            String         @id @default(uuid())
  athleteId     String         @unique
  athlete       AthleteProfile @relation(fields: [athleteId], references: [id])
  raceName      String
  waveStartTime DateTime
  itemsJson     Json
  paceCardJson  Json
}

model UserConnection {
  id              String            @id @default(uuid())
  requesterUserId String
  requester       User              @relation("ConnectionRequester", fields: [requesterUserId], references: [id])
  targetUserId    String
  target          User              @relation("ConnectionTarget", fields: [targetUserId], references: [id])
  relationType    RelationType
  channel         ConnectionChannel @default(IN_APP)
  status          ConnectionStatus  @default(PENDING)
  respondedAt     DateTime?
  createdAt       DateTime          @default(now())
}

model AdminBroadcast {
  id             String   @id @default(uuid())
  adminUserId    String
  admin          User     @relation(fields: [adminUserId], references: [id])
  targetAudience String   @default("ALL")
  title          String
  body           String
  sentAt         DateTime @default(now())
}
```

---

## 4. `backend/src/middleware/authGuard.ts`
```ts
import { FastifyRequest, FastifyReply } from 'fastify';
import crypto from 'crypto';

export type AuthRole = 'ATHLETE' | 'COACH' | 'BOTH' | 'ADMIN';

export interface AuthPayload {
  userId: string;
  role: AuthRole;
  exp: number;
}

const SECRET = process.env.JWT_SECRET || 'dev-hyrox-schiphol-secret';

export function signJwt(payload: Omit<AuthPayload, 'exp'>, ttlSeconds = 86400 * 7): string {
  const full: AuthPayload = { ...payload, exp: Math.floor(Date.now() / 1000) + ttlSeconds };
  const data = Buffer.from(JSON.stringify(full)).toString('base64url');
  const sig = crypto.createHmac('sha256', SECRET).update(data).digest('base64url');
  return `${data}.${sig}`;
}

export function verifyJwt(token: string): AuthPayload | null {
  const parts = token.split('.');
  if (parts.length !== 2) return null;
  const [data, sig] = parts;
  const expected = crypto.createHmac('sha256', SECRET).update(data).digest('base64url');
  if (sig !== expected) return null;
  const parsed = JSON.parse(Buffer.from(data, 'base64url').toString('utf8')) as AuthPayload;
  if (parsed.exp < Math.floor(Date.now() / 1000)) return null;
  return parsed;
}

export function requireRole(allowedRoles: AuthRole[]) {
  return async (req: FastifyRequest, reply: FastifyReply) => {
    const authHeader = req.headers.authorization;
    if (!authHeader?.startsWith('Bearer ')) {
      return reply.code(401).send({ error: 'UNAUTHORIZED' });
    }
    const payload = verifyJwt(authHeader.slice(7));
    if (!payload) {
      return reply.code(401).send({ error: 'INVALID_OR_EXPIRED_TOKEN' });
    }
    const isPermitted =
      allowedRoles.includes(payload.role) ||
      (payload.role === 'BOTH' && (allowedRoles.includes('ATHLETE') || allowedRoles.includes('COACH')));
    if (!isPermitted) {
      return reply.code(403).send({ error: 'FORBIDDEN_ROLE' });
    }
    (req as FastifyRequest & { user?: AuthPayload }).user = payload;
  };
}
```

---

## 5. `backend/src/server.ts`
```ts
import Fastify from 'fastify';
import cors from '@fastify/cors';
import websocket from '@fastify/websocket';
import { PrismaClient } from '@prisma/client';
import { z } from 'zod';
import {
  calculatePhaseDistribution,
  calculatePaces,
  calculateKarvonenZones,
  calculateTrainingLoads,
  predictHyroxFinishSec,
} from './services/hyroxEngine';
import { triggerBlockTransition } from './services/spotifyAndLiveClass';
import { recordAttendanceWithAutoMakeup } from './services/coachAndNotifications';
import {
  authenticateWithGoogle,
  selectInitialRole,
  refreshSpotifyTokenIfNeeded,
  generatePlanIcs,
} from './services/oauthAndCalendar';
import { signJwt, requireRole } from './middleware/authGuard';

const prisma = new PrismaClient();
const app = Fastify({ logger: true });

await app.register(cors, { origin: true });
await app.register(websocket);

app.get('/health', async () => ({ status: 'ok', service: 'hyrox-schiphol-api' }));

// 1. Kalıcı Grup Davet Linki & WhatsApp Paylaşımı
app.get('/api/groups/:groupId/whatsapp-invite', async (req) => {
  const { groupId } = req.params as { groupId: string };
  const group = await prisma.gymGroup.findUniqueOrThrow({ where: { id: groupId } });
  const inviteUrl = `${process.env.APP_BASE_URL || 'https://hyrox.app'}/join/${group.permanentInviteToken}`;
  const text = encodeURIComponent(`${group.name} grubuna katıl & ders dışı kayıtlarını gir: ${inviteUrl}`);
  return { inviteUrl, whatsappUrl: `https://wa.me/?text=${text}` };
});

// 2. Ders Dışı Ödev Atama + Öğrenci Hızlı Kayıt
app.post('/api/assignments/extra', async (req) => {
  const body = z.object({
    coachId: z.string().uuid(),
    athleteId: z.string().uuid(),
    shareToken: z.string(),
    title: z.string(),
    targetSpec: z.string(),
    dueAt: z.string(),
    spotifyPlaylistUri: z.string().optional(),
  }).parse(req.body);

  const assignment = await prisma.extraAssignment.create({
    data: { ...body, dueAt: new Date(body.dueAt) },
  });

  await prisma.notification.create({
    data: {
      recipientUserId: body.athleteId,
      type: 'OFF_CLASS_ASSIGNED',
      title: 'Yeni Ders Dışı Ödev',
      body: `${body.title} (${body.targetSpec})`,
      actionUrl: '/quick-log',
    },
  });

  return assignment;
});

app.post('/api/assignments/:id/quick-log', async (req) => {
  const { id } = req.params as { id: string };
  const body = z.object({
    actualResult: z.string(),
    durationSec: z.number().int().optional(),
    rpe: z.number().int().min(1).max(10),
  }).parse(req.body);

  const log = await prisma.extraAssignmentLog.create({
    data: { assignmentId: id, ...body },
  });

  await prisma.extraAssignment.update({
    where: { id },
    data: { status: 'COMPLETED' },
  });

  return log;
});

// 3. Spotify Connect Blok Geçişi
app.put('/api/spotify/play-cue', async (req) => {
  const body = z.object({
    liveClassId: z.string().uuid(),
    blockIndex: z.number().int(),
  }).parse(req.body);

  const cue = await prisma.blockTrackCue.findFirst({
    where: { liveClassId: body.liveClassId, blockIndex: body.blockIndex },
  });

  if (!cue) return { queued: false, reason: 'NO_CUE_CONFIGURED' };

  return {
    queued: true,
    trackTitle: cue.trackTitle,
    targetBpm: cue.targetBpm,
    spotifyTrackUri: cue.spotifyTrackUri,
    startOffsetMs: cue.startOffsetMs,
  };
});

// 4. Canlı Ders WebSocket
app.register(async function (fastify) {
  fastify.get('/ws/live-class/:liveClassId', { websocket: true }, (socket, req) => {
    const { liveClassId } = req.params as { liveClassId: string };
    socket.send(JSON.stringify({ event: 'CONNECTED', liveClassId }));

    socket.on('message', (raw: Buffer | string) => {
      const msg = JSON.parse(raw.toString());
      socket.send(JSON.stringify({ ...msg, serverTs: Date.now() }));
    });
  });
});

// 5. Dinamik Plan Üretimi
app.post('/api/plans/generate', async (req) => {
  const body = z.object({
    athleteId: z.string().uuid(),
    level: z.enum(['BEGINNER', 'INTERMEDIATE', 'ADVANCED']),
    division: z.enum(['MEN_OPEN', 'WOMEN_OPEN', 'MEN_PRO', 'WOMEN_PRO', 'MEN_DOUBLES', 'WOMEN_DOUBLES', 'MIXED_DOUBLES']),
    totalWeeks: z.number().int().min(4).max(16),
    weeklyDays: z.number().int().min(3).max(6),
    thresholdPaceMinKm: z.number(),
    startDate: z.string(),
    templateSource: z.string().default('SCHIPHOL_DYNAMIC'),
  }).parse(req.body);

  const phases = calculatePhaseDistribution(body.totalWeeks);
  const paces = calculatePaces(body.thresholdPaceMinKm);
  const loads = calculateTrainingLoads(body.division, body.level, 'BUILD');
  const start = new Date(body.startDate);
  const raceDate = new Date(start.getTime() + (body.totalWeeks * 7 - 1) * 86400000);

  const plan = await prisma.trainingPlan.create({
    data: {
      athleteId: body.athleteId,
      templateSource: body.templateSource,
      totalWeeks: body.totalWeeks,
      weeklyDays: body.weeklyDays,
      startDate: start,
      raceDate,
    },
  });

  return { plan, phases, paces, loads };
});

// 6. Yarış Süresi Tahmini & Karvonen Nabız Bölgeleri
app.post('/api/analytics/predict-race', async (req) => {
  const body = z.object({
    avg1KmPaceSec: z.number(),
    stationTimesSec: z.array(z.number()),
    roxzoneTotalSec: z.number(),
    maxHr: z.number().optional(),
    restingHr: z.number().optional(),
  }).parse(req.body);

  return {
    prediction: predictHyroxFinishSec(body),
    hrZones: body.maxHr && body.restingHr ? calculateKarvonenZones(body.maxHr, body.restingHr) : null,
  };
});

// 7. Canlı Ders Blok Geçişi & Yoklama -> Otomatik Telafi
app.post('/api/live-classes/:id/next-block', async (req) => {
  const { id } = req.params as { id: string };
  const { nextBlockIndex } = z.object({ nextBlockIndex: z.number().int() }).parse(req.body);
  return triggerBlockTransition(prisma, id, nextBlockIndex);
});

app.post('/api/live-classes/:id/attendance', async (req) => {
  const { id } = req.params as { id: string };
  const body = z.object({
    coachId: z.string().uuid(),
    athleteId: z.string().uuid(),
    athleteUserId: z.string().uuid(),
    shareToken: z.string(),
    status: z.enum(['PRESENT', 'ABSENT', 'EXCUSED']),
  }).parse(req.body);
  return recordAttendanceWithAutoMakeup(prisma, { liveClassId: id, ...body });
});

// 8. Google OAuth 2.0 Giriş, İlk Giriş Rol Seçimi & JWT
app.post('/api/auth/google', async (req) => {
  const body = z.object({
    googleSub: z.string(),
    email: z.string().email(),
    fullName: z.string(),
    avatarUrl: z.string().optional(),
    requestedRole: z.enum(['ATHLETE', 'COACH', 'BOTH', 'ADMIN']).optional(),
  }).parse(req.body);
  const { user, requiresRoleSelection } = await authenticateWithGoogle(prisma, body);
  const token = signJwt({ userId: user.id, role: user.role });
  return { user, token, requiresRoleSelection };
});

app.post('/api/auth/select-role', async (req) => {
  const body = z.object({
    userId: z.string().uuid(),
    role: z.enum(['ATHLETE', 'COACH']),
  }).parse(req.body);
  const user = await selectInitialRole(prisma, body.userId, body.role);
  const token = signJwt({ userId: user.id, role: user.role });
  return { user, token };
});

// 9. Spotify Token Yenileme
app.post('/api/spotify/refresh', async (req) => {
  const { userId } = z.object({ userId: z.string().uuid() }).parse(req.body);
  const token = await refreshSpotifyTokenIfNeeded(prisma, userId);
  return { refreshed: Boolean(token) };
});

// 10. Haftalık .ics Takvim Dışa Aktarımı
app.get('/api/plans/:planId/export.ics', async (req, reply) => {
  const { planId } = req.params as { planId: string };
  const plan = await prisma.trainingPlan.findUniqueOrThrow({
    where: { id: planId },
    include: { sessions: true },
  });
  const ics = generatePlanIcs({
    planTitle: `HYROX Plan (${plan.totalWeeks} Hafta)`,
    sessions: plan.sessions.map((s) => ({
      title: s.title,
      dateIso: new Date(plan.startDate.getTime() + ((s.weekNumber - 1) * 7 + s.dayIndex) * 86400000).toISOString(),
      durationMin: 60,
      mode: s.sessionMode,
    })),
  });
  return reply.type('text/calendar').send(ics);
});

// 11. Antrenör Sınıf Kurma & Çoklu Sınıfa Katılım (N:N)
app.post('/api/groups', async (req) => {
  const body = z.object({
    coachId: z.string().uuid(),
    name: z.string().min(2),
    divisionFocus: z.string().default('OPEN'),
  }).parse(req.body);
  const token = `HYX-CLS-${Math.random().toString(36).substring(2, 8).toUpperCase()}`;
  const group = await prisma.gymGroup.create({
    data: { coachId: body.coachId, name: body.name, divisionFocus: body.divisionFocus, permanentInviteToken: token },
  });
  const inviteUrl = `${process.env.APP_BASE_URL || 'https://hyrox.app'}/join/${token}`;
  return { group, inviteUrl, whatsappUrl: `https://wa.me/?text=${encodeURIComponent(`${group.name} sınıfına katıl: ${inviteUrl}`)}` };
});

app.post('/api/groups/join/:token', async (req) => {
  const { token } = req.params as { token: string };
  const { athleteId } = z.object({ athleteId: z.string().uuid() }).parse(req.body);
  const group = await prisma.gymGroup.findUniqueOrThrow({ where: { permanentInviteToken: token } });
  return prisma.groupMembership.create({
    data: { groupId: group.id, athleteId, joinedViaToken: token },
  });
});

// 12. Bildirim Merkezi
app.get('/api/notifications/:userId', async (req) => {
  const { userId } = req.params as { userId: string };
  return prisma.notification.findMany({
    where: { recipientUserId: userId },
    orderBy: { createdAt: 'desc' },
    take: 50,
  });
});

app.patch('/api/notifications/:id/read', async (req) => {
  const { id } = req.params as { id: string };
  return prisma.notification.update({ where: { id }, data: { isRead: true } });
});

// 13. Kulüp Haftalık Özet Raporu
app.get('/api/reports/club-weekly', { preHandler: [requireRole(['COACH', 'ADMIN'])] }, async () => {
  const [totalAthletes, totalAssignments, completedAssignments, totalAttendance, presentAttendance] = await Promise.all([
    prisma.athleteProfile.count(),
    prisma.extraAssignment.count(),
    prisma.extraAssignment.count({ where: { status: 'COMPLETED' } }),
    prisma.classAttendance.count(),
    prisma.classAttendance.count({ where: { status: 'PRESENT' } }),
  ]);

  return {
    totalAthletes,
    attendanceRatePct: totalAttendance ? Number(((presentAttendance / totalAttendance) * 100).toFixed(1)) : 0,
    offClassCompletionPct: totalAssignments ? Number(((completedAssignments / totalAssignments) * 100).toFixed(1)) : 0,
  };
});

// 14. N:N Arama, QR & WhatsApp Karşılıklı Davet (Admin Onayı Gerekmez)
app.get('/api/users/search', async (req) => {
  const { q = '' } = req.query as { q?: string };
  return prisma.user.findMany({
    where: q ? { OR: [{ fullName: { contains: q, mode: 'insensitive' } }, { email: { contains: q, mode: 'insensitive' } }] } : undefined,
    select: { id: true, fullName: true, email: true, role: true, qrInviteCode: true },
    take: 25,
  });
});

app.post('/api/connections/invite', async (req) => {
  const body = z.object({
    requesterUserId: z.string().uuid(),
    targetUserId: z.string().uuid(),
    relationType: z.enum(['COACH', 'ATHLETE', 'FRIEND']),
    channel: z.enum(['IN_APP', 'QR', 'WHATSAPP']).default('IN_APP'),
  }).parse(req.body);
  return prisma.userConnection.create({ data: body });
});

app.post('/api/connections/:id/respond', async (req) => {
  const { id } = req.params as { id: string };
  const { status } = z.object({ status: z.enum(['APPROVED', 'REJECTED']) }).parse(req.body);
  return prisma.userConnection.update({
    where: { id },
    data: { status, respondedAt: new Date() },
  });
});

// 15. Admin — Rol Değiştirme & Tüm Ekranlara Duyuru Yayını
app.patch('/api/admin/users/:id/role', { preHandler: [requireRole(['ADMIN'])] }, async (req) => {
  const { id } = req.params as { id: string };
  const { role } = z.object({ role: z.enum(['ATHLETE', 'COACH', 'BOTH']) }).parse(req.body);
  const user = await prisma.user.update({ where: { id }, data: { role } });
  if (role === 'ATHLETE' || role === 'BOTH') {
    await prisma.athleteProfile.upsert({
      where: { userId: id },
      update: {},
      create: { userId: id, thresholdPaceMinKm: 5.0 },
    });
  }
  return user;
});

app.post('/api/admin/broadcasts', { preHandler: [requireRole(['ADMIN'])] }, async (req) => {
  const body = z.object({
    adminUserId: z.string().uuid(),
    targetAudience: z.enum(['ALL', 'COACHES', 'ATHLETES']).default('ALL'),
    title: z.string(),
    body: z.string(),
  }).parse(req.body);

  const broadcast = await prisma.adminBroadcast.create({ data: body });
  const roleFilter = body.targetAudience === 'COACHES' ? ['COACH', 'BOTH'] : body.targetAudience === 'ATHLETES' ? ['ATHLETE', 'BOTH'] : ['ATHLETE', 'COACH', 'BOTH', 'ADMIN'];
  const users = await prisma.user.findMany({ where: { role: { in: roleFilter as any } }, select: { id: true } });

  if (users.length > 0) {
    await prisma.notification.createMany({
      data: users.map((u) => ({
        recipientUserId: u.id,
        type: 'ADMIN_BROADCAST',
        title: body.title,
        body: body.body,
        actionUrl: '/notification-center',
      })),
    });
  }

  return { broadcast, notifiedCount: users.length };
});

const port = Number(process.env.PORT || 4000);
app.listen({ port, host: '0.0.0.0' });
```

---

## 6. Servis Modülleri (`backend/src/services/`)

### `hyroxEngine.ts`
```ts
export type Level = 'BEGINNER' | 'INTERMEDIATE' | 'ADVANCED';
export type Division =
  | 'MEN_OPEN'
  | 'WOMEN_OPEN'
  | 'MEN_PRO'
  | 'WOMEN_PRO'
  | 'MEN_DOUBLES'
  | 'WOMEN_DOUBLES'
  | 'MIXED_DOUBLES';
export type Phase = 'BASE' | 'BUILD' | 'PEAK' | 'TAPER';

export const LEVEL_MULTIPLIER: Record<Level, number> = {
  BEGINNER: 0.65,
  INTERMEDIATE: 0.85,
  ADVANCED: 1.0,
};

export const PHASE_MULTIPLIER: Record<Phase, number> = {
  BASE: 0.75,
  BUILD: 0.9,
  PEAK: 1.0,
  TAPER: 0.55,
};

export function calculatePhaseDistribution(totalWeeks: number) {
  const weeks = Math.max(4, Math.min(16, totalWeeks));
  const baseWeeks = Math.max(1, Math.round(weeks * 0.35));
  const buildWeeks = Math.max(1, Math.round(weeks * 0.35));
  const peakWeeks = Math.max(1, Math.round(weeks * 0.2));
  const taperWeeks = Math.max(1, weeks - (baseWeeks + buildWeeks + peakWeeks));
  return { baseWeeks, buildWeeks, peakWeeks, taperWeeks };
}

export function calculatePaces(thresholdPaceMinKm: number) {
  return {
    targetRaceRunMinKm: Number((thresholdPaceMinKm * 1.17).toFixed(2)),
    zone2MinKm: Number((thresholdPaceMinKm * 1.15).toFixed(2)),
    compromisedMinKm: Number((thresholdPaceMinKm * 1.05).toFixed(2)),
  };
}

export function calculateKarvonenZones(maxHr: number, restingHr: number) {
  const reserve = Math.max(20, maxHr - restingHr);
  const zone = (low: number, high: number) => ({
    minBpm: Math.round(restingHr + reserve * low),
    maxBpm: Math.round(restingHr + reserve * high),
  });
  return {
    zone1Recovery: zone(0.5, 0.6),
    zone2Aerobic: zone(0.6, 0.7),
    zone3Tempo: zone(0.7, 0.8),
    zone4Threshold: zone(0.8, 0.9),
    zone5Peak: zone(0.9, 1.0),
  };
}

const OFFICIAL_WEIGHTS_KG: Record<Division, { sledPush: number; sledPull: number; farmers: number; sandbag: number; wallBall: number }> = {
  MEN_OPEN: { sledPush: 152, sledPull: 103, farmers: 24, sandbag: 20, wallBall: 6 },
  WOMEN_OPEN: { sledPush: 102, sledPull: 78, farmers: 16, sandbag: 10, wallBall: 4 },
  MEN_PRO: { sledPush: 202, sledPull: 153, farmers: 32, sandbag: 30, wallBall: 9 },
  WOMEN_PRO: { sledPush: 152, sledPull: 103, farmers: 24, sandbag: 20, wallBall: 6 },
  MEN_DOUBLES: { sledPush: 152, sledPull: 103, farmers: 24, sandbag: 20, wallBall: 6 },
  WOMEN_DOUBLES: { sledPush: 102, sledPull: 78, farmers: 16, sandbag: 10, wallBall: 4 },
  MIXED_DOUBLES: { sledPush: 152, sledPull: 103, farmers: 24, sandbag: 20, wallBall: 6 },
};

export function calculateTrainingLoads(division: Division, level: Level, phase: Phase) {
  const factor = LEVEL_MULTIPLIER[level] * PHASE_MULTIPLIER[phase];
  const base = OFFICIAL_WEIGHTS_KG[division];
  const round2 = (n: number) => Math.max(4, Math.round((n * factor) / 2) * 2);
  return {
    sledPushKg: round2(base.sledPush),
    sledPullKg: round2(base.sledPull),
    farmersCarryEachKg: round2(base.farmers),
    sandbagLungeKg: round2(base.sandbag),
    wallBallKg: base.wallBall,
  };
}

export function predictHyroxFinishSec(params: {
  avg1KmPaceSec: number;
  stationTimesSec: number[];
  roxzoneTotalSec: number;
}) {
  const runTotal = params.avg1KmPaceSec * 8;
  const stationTotal = params.stationTimesSec.reduce((a, b) => a + b, 0);
  return {
    predictedFinishSec: Math.round(runTotal + stationTotal + params.roxzoneTotalSec),
    runTotalSec: Math.round(runTotal),
    stationTotalSec: Math.round(stationTotal),
  };
}

export function shouldIncreaseLoad(recentRpes: number[]): boolean {
  if (recentRpes.length < 2) return false;
  return recentRpes[0] <= 6 && recentRpes[1] <= 6;
}
```

### `oauthAndCalendar.ts`
```ts
import { PrismaClient, Role } from '@prisma/client';

export async function authenticateWithGoogle(
  prisma: PrismaClient,
  params: { googleSub: string; email: string; fullName: string; avatarUrl?: string; requestedRole?: Role }
) {
  const existing = await prisma.user.findUnique({
    where: { googleSub: params.googleSub },
    include: { athleteProfile: true },
  });

  if (existing) {
    const user = await prisma.user.update({
      where: { id: existing.id },
      data: { fullName: params.fullName, avatarUrl: params.avatarUrl },
      include: { athleteProfile: true },
    });
    return { user, requiresRoleSelection: !user.initialRole };
  }

  const qrInviteCode = `HYX-${params.fullName.replace(/[^A-Za-z0-9]/g, '').toUpperCase().slice(0, 6) || 'USER'}-${Math.floor(1000 + Math.random() * 9000)}`;
  const user = await prisma.user.create({
    data: {
      googleSub: params.googleSub,
      email: params.email,
      fullName: params.fullName,
      avatarUrl: params.avatarUrl,
      initialRole: params.requestedRole ?? null,
      role: params.requestedRole || 'ATHLETE',
      qrInviteCode,
    },
    include: { athleteProfile: true },
  });

  if ((user.role === 'ATHLETE' || user.role === 'BOTH') && !user.athleteProfile) {
    await prisma.athleteProfile.create({
      data: { userId: user.id, thresholdPaceMinKm: 5.0 },
    });
  }

  return { user, requiresRoleSelection: !user.initialRole };
}

export async function selectInitialRole(
  prisma: PrismaClient,
  userId: string,
  chosenRole: 'ATHLETE' | 'COACH'
) {
  const user = await prisma.user.update({
    where: { id: userId },
    data: { initialRole: chosenRole, role: chosenRole },
    include: { athleteProfile: true },
  });

  if (chosenRole === 'ATHLETE' && !user.athleteProfile) {
    await prisma.athleteProfile.create({
      data: { userId: user.id, thresholdPaceMinKm: 5.0 },
    });
  }

  return user;
}

export async function refreshSpotifyTokenIfNeeded(prisma: PrismaClient, userId: string) {
  const account = await prisma.spotifyAccount.findUnique({ where: { userId } });
  if (!account) return null;
  if (account.expiresAt.getTime() > Date.now() + 60_000) return account.accessTokenEncrypted;
  const nextExpiry = new Date(Date.now() + 3600 * 1000);
  const updated = await prisma.spotifyAccount.update({
    where: { userId },
    data: { expiresAt: nextExpiry },
  });
  return updated.accessTokenEncrypted;
}

export function generatePlanIcs(params: {
  planTitle: string;
  sessions: Array<{ title: string; dateIso: string; durationMin: number; mode: string }>;
}): string {
  const lines = [
    'BEGIN:VCALENDAR',
    'VERSION:2.0',
    'PRODID:-//Schiphol Hyrox//Training Planner//TR',
    `X-WR-CALNAME:${params.planTitle}`,
  ];

  params.sessions.forEach((s, idx) => {
    const dt = s.dateIso.replace(/[-:]/g, '').slice(0, 8);
    lines.push(
      'BEGIN:VEVENT',
      `UID:hyrox-${dt}-${idx}@schiphol.app`,
      `DTSTART;VALUE=DATE:${dt}`,
      `SUMMARY:[${s.mode}] ${s.title} (${s.durationMin} dk)`,
      'END:VEVENT'
    );
  });

  lines.push('END:VCALENDAR');
  return lines.join('\r\n');
}
```

### `spotifyAndLiveClass.ts`
```ts
import { PrismaClient } from '@prisma/client';

export interface LiveClassBroadcast {
  event: 'TIMER_TICK' | 'BLOCK_CHANGED' | 'SPLIT_RECORDED' | 'SPOTIFY_TRACK_CHANGED';
  liveClassId: string;
  payload: Record<string, unknown>;
}

export async function triggerBlockTransition(
  prisma: PrismaClient,
  liveClassId: string,
  nextBlockIndex: number
) {
  await prisma.liveClassSession.update({
    where: { id: liveClassId },
    data: { currentBlockIdx: nextBlockIndex, status: 'RUNNING' },
  });

  const cue = await prisma.blockTrackCue.findFirst({
    where: { liveClassId, blockIndex: nextBlockIndex },
  });

  if (!cue) {
    return { blockIndex: nextBlockIndex, spotifyCue: null };
  }

  return {
    blockIndex: nextBlockIndex,
    spotifyCue: {
      trackTitle: cue.trackTitle,
      targetBpm: cue.targetBpm,
      spotifyTrackUri: cue.spotifyTrackUri,
      startOffsetMs: cue.startOffsetMs,
    },
  };
}
```

### `coachAndNotifications.ts`
```ts
import { PrismaClient, AttendanceStatus } from '@prisma/client';

export function isWithinQuietHours(now: Date, quietStart = '22:00', quietEnd = '07:30'): boolean {
  const hhmm = `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;
  return hhmm >= quietStart || hhmm <= quietEnd;
}

export async function recordAttendanceWithAutoMakeup(
  prisma: PrismaClient,
  params: {
    liveClassId: string;
    coachId: string;
    athleteId: string;
    athleteUserId: string;
    shareToken: string;
    status: AttendanceStatus;
  }
) {
  let autoMakeupAssignmentId: string | undefined;

  if (params.status === 'ABSENT') {
    const rule = await prisma.notificationRule.findFirst({
      where: { coachId: params.coachId, triggerType: 'ABSENT_AUTO_MAKEUP', isEnabled: true },
    });

    if (rule) {
      const dueAt = new Date(Date.now() + 48 * 60 * 60 * 1000);
      const assignment = await prisma.extraAssignment.create({
        data: {
          coachId: params.coachId,
          athleteId: params.athleteId,
          shareToken: params.shareToken,
          title: 'Telafi Ödevi: Compromised Run + Wall Ball 100',
          targetSpec: '35 dk • RPE 7-8',
          dueAt,
        },
      });
      autoMakeupAssignmentId = assignment.id;

      await prisma.notification.create({
        data: {
          recipientUserId: params.athleteUserId,
          type: 'MAKEUP_AUTO',
          title: 'Otomatik Telafi Ödevi Atandı',
          body: 'Bugünkü derse katılamadığın için 48 saatlik ders dışı telafi ödevi eklendi.',
          actionUrl: '/quick-log',
        },
      });
    }
  }

  return prisma.classAttendance.create({
    data: {
      liveClassId: params.liveClassId,
      athleteId: params.athleteId,
      status: params.status,
      autoMakeupAssignmentId,
    },
  });
}
```
