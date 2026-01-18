// ===========================
// Prisma Config
// ===========================
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ===========================
// Enums
// ===========================
enum UserRole {
  ADMIN
  TEACHER
  PARENT
}

enum AttendanceStatus {
  PRESENT
  ABSENT
  LATE
}

enum PaymentStatus {
  PENDING
  PAID
  OVERDUE
}

enum CheckType {
  CHECK_IN
  CHECK_OUT
}

// ===========================
// Core Models
// ===========================

model School {
  id          String   @id @default(uuid())
  name        String
  address     String?
  isActive    Boolean  @default(true)

  users       User[]
  students    Student[]
  teachers    Teacher[]
  parents     Parent[]
  feePlans    FeePlan[]

  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}

model User {
  id                 String    @id @default(uuid())
  authProviderUserId String    @unique // Clerk / Auth0 userId
  role               UserRole
  email              String    @unique
  isActive            Boolean   @default(true)

  schoolId           String
  school             School    @relation(fields: [schoolId], references: [id])

  teacher            Teacher?
  parent             Parent?

  createdAt          DateTime  @default(now())
  updatedAt          DateTime  @updatedAt
}

// ===========================
// Role-Specific Profiles
// ===========================

model Teacher {
  id          String   @id @default(uuid())
  userId      String   @unique
  user        User     @relation(fields: [userId], references: [id])

  schoolId    String
  school      School   @relation(fields: [schoolId], references: [id])

  students    StudentTeacher[]

  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}

model Parent {
  id          String   @id @default(uuid())
  userId      String   @unique
  user        User     @relation(fields: [userId], references: [id])

  schoolId    String
  school      School   @relation(fields: [schoolId], references: [id])

  students    StudentParent[]

  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}

// ===========================
// Students
// ===========================

model Student {
  id          String   @id @default(uuid())
  firstName   String
  lastName    String
  dob         DateTime
  isActive    Boolean  @default(true)

  schoolId    String
  school      School   @relation(fields: [schoolId], references: [id])

  parents     StudentParent[]
  teachers    StudentTeacher[]
  attendance  Attendance[]
  checkLogs   CheckLog[]
  invoices    FeeInvoice[]

  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}

// ===========================
// Join Tables
// ===========================

model StudentParent {
  id          String   @id @default(uuid())
  studentId   String
  parentId    String

  student     Student  @relation(fields: [studentId], references: [id])
  parent      Parent   @relation(fields: [parentId], references: [id])

  @@unique([studentId, parentId])
}

model StudentTeacher {
  id          String   @id @default(uuid())
  studentId   String
  teacherId   String

  student     Student  @relation(fields: [studentId], references: [id])
  teacher     Teacher  @relation(fields: [teacherId], references: [id])

  @@unique([studentId, teacherId])
}

// ===========================
// Attendance & Check-in/out
// ===========================

model Attendance {
  id          String             @id @default(uuid())
  studentId   String
  date        DateTime
  status      AttendanceStatus

  student     Student            @relation(fields: [studentId], references: [id])

  createdAt   DateTime           @default(now())
  updatedAt   DateTime           @updatedAt

  @@unique([studentId, date])
}

model CheckLog {
  id          String    @id @default(uuid())
  studentId   String
  type        CheckType
  timestamp   DateTime @default(now())

  student     Student  @relation(fields: [studentId], references: [id])
}

// ===========================
// Fees & Payments
// ===========================

model FeePlan {
  id          String    @id @default(uuid())
  name        String
  amount      Float

  schoolId    String
  school      School   @relation(fields: [schoolId], references: [id])

  invoices    FeeInvoice[]

  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
}

model FeeInvoice {
  id          String         @id @default(uuid())
  studentId   String
  feePlanId  String
  dueDate    DateTime
  status     PaymentStatus  @default(PENDING)

  student    Student        @relation(fields: [studentId], references: [id])
  feePlan    FeePlan        @relation(fields: [feePlanId], references: [id])
  payments   Payment[]

  createdAt  DateTime       @default(now())
  updatedAt  DateTime       @updatedAt
}

model Payment {
  id          String    @id @default(uuid())
  invoiceId   String
  amount      Float
  paidAt      DateTime @default(now())

  invoice     FeeInvoice @relation(fields: [invoiceId], references: [id])
}
