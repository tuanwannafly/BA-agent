# BA Agent — Business Analyst Agent với 16 Skills tích hợp

**Version:** 1.1.0  
**Ngày:** 2026-07-15  
**Trạng thái:** Production-ready  
**Base:** Tích hợp 16 plugins skills từ awesome-claude-code-subagents  
**Pilot:** Đã pivot driver sang `psycopg[binary,pool]` (2026-07-15) sau khi pilot test cho thấy asyncpg tương thích không đủ với Doltgres Beta — xem `plan.md` mục 9.

---

## 📋 Tổng quan

BA Agent là một AI agent tổng hợp được thiết kế để trở thành **Business Analyst toàn diện** cho dự án phần mềm. Agent này kết hợp **16 chuyên môn** (skills) từ bộ `awesome-claude-code-subagents` để đảm nhận đầy đủ năng lực của một BA chuyên nghiệp, từ thu thập yêu cầu đến ra quyết định chiến lược.

### 🎯 Mục tiêu chính

1. **Là nơi duy nhất** giữ context dự án đã được "chốt" (locked) — có version, có audit trail
2. **Elicitation thông minh** — hội thoại với stakeholder để rút ra requirement rõ ràng
3. **Reconciliation tự động** — phát hiện xung đột giữa thông tin mới và context đã chốt
4. **Drift detection** — so sánh code thực tế với context, cảnh báo khi lệch
5. **Timeline tracking** — theo dõi feature mới và cập nhật roadmap
6. **Quality assurance** — đảm bảo output đạt chuẩn BA chuyên nghiệp

---

## 🏗️ Kiến trúc

```
┌─────────────────────────────────────────────────────────┐
│                   BA Agent Core                         │
│              (Orchestrator + Router)                    │
└───────────────────┬─────────────────────────────────────┘
                    │
        ┌───────────┴───────────┐
        │                       │
        ▼                       ▼
┌──────────────┐      ┌──────────────────┐
│   Modules    │      │   Skills (16)    │
│  (4 core)    │◄─────┤   Integrated     │
└──────────────┘      └──────────────────┘
        │
        ├─ Intake / Elicitation
        ├─ Reconciliation
        ├─ Drift Detector
        └─ Timeline Tracker
```

### 🔧 4 Modules chính (theo plan mục 3)

| Module | Vai trò | Skills chính |
|--------|---------|--------------|
| **Intake / Elicitation** | Hội thoại với user để rút requirement | business-analyst, ux-researcher, assumption-mapping |
| **Reconciliation** | So thông tin mới với context đã chốt | business-analyst, scrum-master, product-manager |
| **Drift Detector** | So sánh code thực tế với context | technical-writer, license-engineer |
| **Timeline Tracker** | Cập nhật roadmap từ GitHub Issues | project-manager, scrum-master |

### 🎓 16 Skills tích hợp (theo plan mục 2)

#### Core BA Skills (12 skills — map trực tiếp vào 3 modules)

1. **business-analyst** — Requirements elicitation, BRD, functional spec
2. **assumption-mapping** — VUBF risk mapping cho mỗi yêu cầu
3. **product-manager** — Đối chiếu với product vision, roadmap
4. **ux-researcher** — User research, persona, journey mapping
5. **backlog-grooming** — Definition of Ready, story refinement
6. **scrum-master** — Impediment detection, agile facilitation
7. **project-manager** — Milestone planning, risk register, critical path
8. **legal-advisor** — Compliance, IP, contract review
9. **license-engineer** — Open source license, dependency compliance
10. **technical-writer** — Documentation, API reference, user guide
11. **content-quality-editor** — Strip AI patterns, editorial quality

#### Supporting Skills (4 skills — biết để không đi ngược hướng)

12. **content-marketer** — Content strategy, SEO
13. **customer-success-manager** — Customer health, retention
14. **growth-loops** — Product-led growth, viral mechanics
15. **sales-engineer** — Technical pre-sales, POC

#### Out of Scope (1 skill)

16. **wordpress-master** — WordPress-specific execution (không tích hợp vào BA core)

---

## 🚀 Cài đặt

### Yêu cầu

- Python 3.11+
- Doltgres (PostgreSQL-compatible với Git versioning)
- **Postgres async driver: `psycopg[binary,pool]`** (thay cho `asyncpg` — pilot 2026-07-15, xem `plan.md` mục 9 + 10)
- Discord Bot Token
- GitHub Personal Access Token hoặc GitHub App
- LiteLLM (multi-provider LLM router)

### Cài đặt nhanh

```bash
cd ba-agent
pip install -r requirements.txt
cp config/.env.example config/.env
# Điền các API key vào .env
python -m ba_agent.core.orchestrator
```

---

## 📚 Tài liệu

- [Quick Start](docs/quick-start.md)
- [Architecture](docs/architecture.md)
- [Skills Reference](docs/skills.md)
- [API Reference](docs/api.md)
- [Deployment](docs/deployment.md)

---

## 🧪 Testing

Có 3 bộ test, chạy theo thứ tự:

```bash
# 1. Structure + import smoke test (không cần DB)
python tests/run_tests.py

# 2. Unit test module + LLM router (không cần DB thật, dùng mock)
pytest tests/test_modules.py tests/test_llm_router.py -v

# 3. Integration test ContextStore ↔ Doltgres (cần Docker)
docker compose up -d doltgresql
pytest tests/test_context_store.py -v

# Hoặc smoke test nhanh không cần pytest (verify 2 blocker cũ của asyncpg đã hết):
python scripts/test_psycopg_smoke.py
```

---

## 📝 License

MIT License

---

## 🤝 Contributing

Đây là dự án nội bộ, liên hệ team lead trước khi contribute.

---

## 📞 Support

- Discord: #ba-agent-support
- Email: ba-agent@company.com
- Docs: docs/

---

**Tác giả:** BA Agent Team  
**Base:** awesome-claude-code-subagents (16 skills)  
**Plan:** plan.md (Draft v4, 2026-07-15)
