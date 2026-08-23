# SC Coach / Giáo Án Pro — hướng dẫn Agent

Sản phẩm của **Cao Sỹ Cường**: hệ sinh thái cho HLV và CLB bóng đá Việt Nam.
Tên thương hiệu hiện tại trong app: **Sỹ Cường Pro** / **Giáo Án Pro**.

## Mục tiêu sản phẩm

Website + desktop app + mobile app cho HLV/CLB, đạt mức chuyên nghiệp như các đối thủ hàng đầu (Hudl, Coach Paint, Tactical Pad…), phù hợp ngữ cảnh Việt Nam.

Phạm vi chức năng dài hạn:

- Thư viện bài tập mẫu (lọc độ tuổi, chủ đề, số người)
- Bảng chiến thuật vẽ trên sân (kéo cầu thủ, dụng cụ, đường, vùng)
- Mẫu chơi / playbook đội nổi tiếng (có nguồn trích dẫn, không bịa)
- Xuất ảnh (PNG) và PDF giáo án
- AI Coach: tạo sơ đồ từ mô tả text
- Sau này: nạp video → AI phân tích chiến thuật → gợi ý bài tập từ thư viện
- Website có CTA / deep link tới app máy tính và mobile
- Tài khoản HLV / CLB, phân quyền, đồng bộ cloud (thay localStorage)

## Hiện trạng codebase (cập nhật khi đổi)

- App coach hiện có trong repo: `apps/coach/sy-cuong-pro.html` (Sỹ Cường Pro / Giáo Án Pro).
- Cloud env config: `.cursor/environment.json` (install kiểm tra Node/pnpm/Python).
- App hiện tại: canvas SVG pitch, AI Coach (Gemini / Anthropic), animation, lưu localStorage, xuất PDF qua in trình duyệt.
- **Chưa có:** monorepo web/desktop/mobile đầy đủ, auth cloud, thư viện bài tập CMS, phân tích video, deploy production.

Khi scaffold xong, cập nhật mục này và ghi rõ lệnh chạy thật.

## Quy tắc miền (bắt buộc)

- UI tiếng Việt trước; key/identifier trong code dùng English.
- Không bịa số liệu cầu thủ, tỷ số, thống kê trận, hoặc “sự thật” về đội nổi tiếng. Playbook đội mẫu phải ghi nguồn hoặc ghi rõ là diễn giải giáo án.
- Bài tập phải có tối thiểu: tên, độ tuổi (U5–7 / U8–10 / U11–14 / U15–18 / 18+), số người, mục tiêu, thời lượng, mô tả / điểm huấn luyện.
- Tọa độ sân chuẩn trong app hiện tại: viewBox **1050×680** (landscape). Hỗ trợ loại sân: full (11), half, small (7), blank, pa (tấn công dọc), pd (phòng ngự dọc).
- Không commit `.env`, API key (Gemini `AIza…`, Anthropic `sk-…`), license, video gốc, dump DB.
- Không gọi API key AI trực tiếp từ client ở bản production mới — chuyển qua backend / worker.
- Mỗi task Agent: một outcome rõ, mở PR (hoặc diff sạch); không “làm cả hệ sinh thái” trong một lần.

## Stack mục tiêu (khi tách khỏi single HTML)

Ưu tiên TypeScript monorepo (có thể điều chỉnh nếu chủ repo chốt khác):

```text
apps/web       — Next.js (website + thư viện + CTA app)
apps/desktop   — Electron hoặc Tauri (bọc UI pitch)
apps/mobile    — Expo (iOS + Android)
apps/api       — Auth, CLB, media, job
apps/worker    — Phân tích video / AI (Python sau này)
packages/pitch — Bảng sân dùng chung
packages/drills
packages/tactics
```

Chưa có monorepo thì **đừng** tạo toàn bộ cùng lúc. Làm theo phase bên dưới.

## Phase (làm đúng phase được giao)

1. **Nền:** `AGENTS.md`, `.gitignore`, đưa code SC Coach vào git (Private), Cloud Environment.
2. **Website MVP:** landing, `/drills`, playbook mẫu, CTA tải app — chưa video.
3. **Pitch board dùng chung:** tách từ HTML hiện tại → package; export PNG + PDF.
4. **Desktop + Mobile:** bọc UI; đồng bộ cloud thay localStorage.
5. **CLB / auth / phân quyền.**
6. **Video + AI gợi ý bài tập** (cuối cùng; cần storage + worker).

Nếu user không nêu phase: hỏi trước khi build lớn; mặc định chỉ làm thay đổi nhỏ, an toàn.

## Lệnh (bổ sung khi có project)

Ghi lệnh thật vào đây sau khi scaffold. Tạm thời:

```bash
# Mở bảng chiến thuật hiện tại (macOS)
open apps/coach/sy-cuong-pro.html

# Hoặc static server
pnpm dlx serve apps/coach -p 4173
```

Khi có `package.json`:

```bash
pnpm install
pnpm --filter web dev
pnpm lint
pnpm test
```

Agent phải chạy lint/test **đã có trong repo** trước khi coi task xong. Không thêm framework test mới trừ khi được yêu cầu.

## Git & PR

- Nhánh làm việc: `cursor/<ten-viec>-0680` (hoặc theo convention repo).
- Commit rõ ràng, tiếng Việt hoặc English đều được; một ý một commit khi hợp lý.
- Không force-push `main`. Không commit secret.
- Repo sản phẩm nên **Private**.

## Cursor Cloud specific instructions

- Cần Node 22 + pnpm khi đã có monorepo JS/TS.
- Python 3.12 chỉ khi làm worker video.
- Không giả định GPU trên Cloud Agent mặc định — không train / infer video nặng trên VM cloud.
- Secrets (API keys, DB, S3) chỉ qua Cursor Dashboard Secrets / env runtime — không hardcode.
- File media lớn (`.mp4`) nằm ngoài git; dùng URL / object storage.
- Nếu chưa có `.cursor/environment.json`, ưu tiên setup Environment trên dashboard rồi commit file khi ổn định.

## Định hướng chất lượng “chuyên nghiệp”

- Một composition rõ mỗi màn hình; brand **Sỹ Cường / Giáo Án Pro** là tín hiệu hero trên surface marketing.
- Pitch board: ưu tiên thao tác HLV thật (kéo thả, undo, export) hơn hiệu ứng.
- Tránh dump style guide dài vào Rules — dùng linter/formatter khi đã có.
- Tham chiếu đối thủ chỉ để **mức năng năng + UX**, không copy branding/asset có bản quyền.
