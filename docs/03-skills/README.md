## Mục đích và phạm vi

Tài liệu này ghi kết quả khảo sát skill cho T-180 tại runtime N9 1.243 ngày 2026-11-27. `skill-inventory.csv` liệt kê từng `SKILL.md` của năm repository tại revision đã khóa. Bảng dưới đây là quyết định điều phối và mức chứng cứ, không phải lệnh cài đặt. Source ERPNext ứng viên là fork `greenmails2001/erpnext` `34b3f4b2bb88a1f6c25dadcd92041e82f30ad42a`; checkout `/u01/apps/erpnext/source` ở `e1fac2d0328ffcc7b86d6b4bac2886cff7cd5f3d` và khai báo Frappe `>=17.0.0-dev,<18.0.0`, Python `>=3.14`. Container staging đang chạy ERPNext 16.60.0/Frappe 16.60.2. Vì hai revision không trùng nhau, mọi kết luận về v17 là kết luận về source, chưa phải nghiệm thu live v17 hoặc G1.

## Skill inventory và kiểm tra nguồn

| Nguồn | Revision | `SKILL.md` | Giấy phép kiểm tra | Version và dependency | Quyết định hiện tại |
| --- | --- | ---: | --- | --- | --- |
| `frappe/skills` | `d213dce39942c969293e9fe7feb96ab33cbba25c` | 12 | Không thấy LICENSE ở root; cần xác minh từng skill trước khi phân phối | `frappe-app-dev` dùng Pilot, Guard MCP; `deep-app-audit` gọi agent subprocess, `review-ui-states` cần Playwright | Chỉ tham khảo; `frappe-app-dev` giả định Pilot, không khớp staging Docker hiện tại |
| `OpenAEC-Foundation/Frappe_Claude_Skill_Package` | `36cfa807518f48e4210fac2a5afc6adafad4c53e` | 61 | README/package.json ghi MIT, `LICENSE.md` chứa LGPL-3.0: mâu thuẫn cần owner làm rõ | Tuyên bố Frappe v14–v16; package Node không chứng minh tương thích v17; script website deploy dùng `requests` và ghi Web Page/Website Settings | Không import/bind trong T-180 |
| `venetanji/erpnext-skills` | `0fdf2f865430864469796e59262244bcd2d97562` | 1 | README ghi “MIT (to be added)”, không có LICENSE | v14–v16; script `cancel_and_amend_je.py` ghi Journal Entry/Bank Transaction; cần bench/site | Không import/bind; cần giấy phép và review script |
| `akhilkp11/frappe-erpnext-skill` | `033f0bd6855350ca47b106486a958198f8a14169` | 17 | Không thấy LICENSE ở root | README ghi v15/v16; bốn helper script, trong đó `detect_env.sh`, `hooks_audit.py`, `frappe_lint.py` thiên về đọc, `backup_status.sh` đọc backup metadata; `install.sh` có tác động cài | Không import/bind trước giấy phép, review và kiểm tra API v17 |
| `Dkm0315/frappe-agent` | `b0b08098bdb0c022a3bfecf53a6478902f8a5a08` | 18 | MIT ở LICENSE | Skill `frappe-erpnext` chỉ là hướng dẫn, không có script/dependency riêng; không tuyên bố bảo đảm v17 | Một skill đã import, bind chọn lọc và dùng trong run T-180 |

`skill-inventory.csv` là inventory đường dẫn và chỉ dấu rủi ro tự động cho **109** skill; `review_state=indexed` nghĩa là đã đọc/index nguồn, **chưa** phải phê duyệt bảo mật từng skill. Script inventory dùng việc có mặt của từ khóa để ưu tiên review; không suy diễn script đã được thực thi. Cần review code đầy đủ, dependency, quyền và license trước khi import bất kỳ candidate nào khác. Không chạy script của bên thứ ba trong khảo sát này.

### Script, dependency và quyền cần review trước khi dùng

| Nguồn / file đã xem | Tác động nhận diện từ source | Dependency / quyền cần có | Kết luận |
| --- | --- | --- | --- |
| Dkm0315 `skills/frappe-erpnext/SKILL.md` | Chỉ hướng dẫn chọn lớp tùy biến; không có file script dưới skill | Agent đọc source; không cần package phụ | Phù hợp routing trong run đọc, không cấp quyền site |
| akhil `frappe-dev-workflow/scripts/detect_env.sh`, `frappe-testing-debugging/scripts/hooks_audit.py`, `frappe-code-review/scripts/frappe_lint.py`, `frappe-devops/scripts/backup_status.sh` | Đọc bench, hooks, source và metadata backup; script báo cáo có thể lộ tên site/path, nên lọc output khi lưu | Bash/Python, đọc bench và backup; `install.sh` riêng có thể ghi skill directories | Chưa chạy; review riêng trước khi dùng trên staging |
| venetanji `skills/erpnext/scripts/cancel_and_amend_je.py` | Gọi `.cancel()` và tạo Journal Entry thay thế, cập nhật liên kết Bank Transaction; dry-run không đủ để tự cho phép chạy | Bench/Frappe và quyền kế toán ghi | Loại khỏi routing T-180 |
| OpenAEC `skills/source/ops/frappe-ops-website-deploy/scripts/deploy.py` | REST POST/PUT Web Template, Web Page, Website Settings; ví dụ CLI đưa API key vào argv | Python `requests`, credential và quyền ghi website | Loại khỏi routing; xung đột license và ngoài quyền deploy |
| frappe/skills `skills/deep-app-audit/scripts/run_audit.py`, `skills/review-ui-states/scripts/smoke.mjs`, `skills/ship-it/scripts/watch-pr.sh` | Khởi chạy agent/subprocess, browser/local server hoặc theo dõi PR; cần chạy foreground và giới hạn theo issue | Agent CLI/Playwright/Guard/Pilot tùy workflow | Chỉ review tham khảo; không gọi script trong T-180 |

Inventory đã kiểm tra file trong năm checkout và README/manifest ở revision ghi trên. Bảng là **triage**, chưa chứng minh mọi nhánh code của từng script an toàn. Không đưa token vào argv, log hoặc báo cáo, kể cả khi ví dụ của nguồn làm vậy.

## Registry và binding đã xác minh

| Skill | Workspace ID | Nguồn | Trạng thái | Đối tượng |
| --- | --- | --- | --- | --- |
| `frappe-erpnext` | `b703a277-1acf-430f-9384-65493706436c` | `Dkm0315/frappe-agent/skills/frappe-erpnext` tại revision trên | Đã import; `multica skill get --with-content` khớp file nguồn; không có script trong thư mục skill | `agent skills list` trả `enabled=true` cho lead `ff442e29-adc9-4c2b-8ac9-47f0cebfcdd9` và Engineer `43d58d72-5cad-4e37-82e4-ed34038bbc2f`. Agent functional `0fb30f78-f0e3-4010-bf4e-568f0610b730` cũng có skill theo `agent list`. |

Thư viện skill workspace, binding agent, file runtime-local và skill của plugin Codex là bốn phạm vi khác nhau. Chỉ binding workspace `enabled=true` mới cho phép agent Multica dùng skill trong run. Việc import không tự cấp quyền ERPNext, DB, SSH, production hay deploy. Gán skill cho agent khác cần review theo đúng issue và owner; T-180 không thay binding nào.

## Coverage matrix

Ký hiệu: **A** = có hướng dẫn đã bind trong workspace; **C** = nguồn candidate chỉ tham khảo, chưa bind hoặc chưa đủ license/version; **G** = thiếu skill chuyên biệt và cần tạo/review sau khi có issue, tiêu chí và owner. Chỉ A được xem là sẵn sàng để dùng ngay; A không có nghĩa là đã nghiệm thu hành vi trên site.

| Vai trò | Coverage | Định tuyến cụ thể |
| --- | --- | --- |
| Business Analyst | A+C | `frappe-erpnext` để xác định native/config/custom; cần PRD và source chứng minh |
| ERP Functional Consultant | A+C | `frappe-erpnext`; candidate `venetanji/erpnext` v16 chỉ để đối chiếu |
| Finance User | A+C | `frappe-erpnext`; candidate accounting của akhil, chưa bind |
| Procurement User | A+C | `frappe-erpnext`; đối chiếu Buying source và site |
| Warehouse User | A+C | `frappe-erpnext`; đối chiếu Stock source và site |
| Project Manager | A+G | `frappe-erpnext` cho Projects gốc; cần playbook Project Control/EVM |
| Planner | A+G | Native Task/Gantt cần Fit-Gap; thiếu baseline và earned schedule skill |
| Quantity Surveyor | G | Chưa có BOQ/physical quantity skill đa ngành đã review |
| Cost Controller | A+G | Native costing guidance; thiếu reconciliation và anti-double-counting policy |
| EVM Expert | G | Không có EVM formula/measurement skill đã duyệt; chờ G3 |
| Solution Architect | A+C | `frappe-erpnext`; candidate Frappe architecture chưa đủ v17 validation |
| Frappe Developer | A+C | `frappe-erpnext`; candidate app/DocType/permissions cần review trước bind |
| UI/UX Designer | C | Workspace có skill thiết kế chung, chưa review/bind cho squad ERPNext |
| QA Engineer | C+G | Candidate testing v14–v16; cần golden dataset và permission tests |
| Security Reviewer | C+G | Candidate permission/review; cần test project-level RBAC từng surface |
| DevOps Engineer | C | Candidate ops có script ghi/deploy; cần giới hạn issue và staging cụ thể |
| Maintenance Engineer | C | Candidate backup/upgrade, chưa nghiệm thu restore hoặc v17 |
| Operations Engineer | C | Candidate bench/ops, chưa cấp quyền site/production |
| Technical Writer | C | Skill writing chung cần review/bind theo vai trò; dùng source làm căn cứ |
| User Support | A+G | `frappe-erpnext` cho định tuyến chức năng; thiếu SOP theo persona |
| Training Agent | G | Chờ PRD, User Manual và UAT trước viết skill đào tạo |

## Deduplication và routing policy

1. **ERPNext general knowledge:** `frappe-erpnext` (đã bind) trùng mục đích định tuyến với `venetanji/erpnext`; giữ một entry hiện tại. Nguồn venetanji có data model chi tiết hơn nhưng license chưa hoàn chỉnh và chỉ tới v16.
2. **Customization/DocType:** `frappe-customization`/`frappe-doctype-design` của Dkm0315, `erpnext-customization`/`frappe-doctype-design` của akhil và OpenAEC `frappe-impl-customapp` có phần trùng. Chọn một candidate theo task sau khi review license/version/API; không import cả bộ.
3. **Security và testing:** Frappe upstream `frappe-code-review`, akhil `frappe-security-permissions`/`frappe-testing-debugging`, OpenAEC permissions/testing trùng checklist. Không gộp các rule chưa kiểm chứng vào instruction chung. Đối chiếu thực tế Frappe tại revision/site rồi mới chọn.
4. **Operations:** `frappe-app-dev` upstream mặc định Pilot, OpenAEC có script deploy, akhil có `install.sh`; các workflow này không phải quyền chạy trên staging Docker. Chỉ chọn công cụ đọc phù hợp, sau review và issue cụ thể.
5. **EVM/BOQ:** năm nguồn không cung cấp EVM Algorithm Specification hoặc golden dataset được chuyên gia duyệt. Skill mới, nếu cần, phải dẫn về formula catalog đã duyệt G3; không để LLM tính KPI chính thức.

Agent tự chọn skill đã bind khi task phù hợp; người dùng không cần nhắc tên mỗi lần. Trong mỗi run, agent ghi skill ID, nội dung đã đọc, source revision/site, hành động thực tế và kết quả. Nếu skill hướng dẫn lệnh sai version hoặc vượt quyền, source/site và issue scope thắng. Khi G1 chưa chọn target, dùng v16 làm AS-IS; chỉ nghiên cứu v17-dev trên source. Import/bind thêm là thay đổi có review riêng, không chạy hàng loạt. Đối với Claude Code, chỉ phân phối bản đã review/bind cho agent đúng runtime; không sao chép toàn bộ thư viện hoặc context project khác.

## Bài kiểm tra dùng skill trong run thật

**Câu hỏi kiểm tra T-180:** “Project `percent_complete` và costing hiện có thể dùng trực tiếp làm EV/AC chính thức không?” Lead đã đọc `frappe-erpnext` qua file runtime và `multica skill get --with-content`, áp dụng chỉ dẫn phân định native/config/custom vào source ERPNext tại checkout dự án và bản code/container staging v16. Lệnh đọc: `git rev-parse HEAD`, `rg -n 'percent_complete_method|update_costing|ProjectCostQueries' ...`, `sed -n '260,395p' erpnext/projects/doctype/project/project.py`, `docker exec erpnext-staging-backend-1 bench version`, và Python đọc `project.json` trong container (không ghi site).

**Quan sát:** v16 site có `Project.percent_complete_method` gồm Manual, Task Completion, Task Progress, Task Weight, cùng `total_costing_amount`, `total_purchase_cost`, `total_consumed_material_cost`. Source v17-dev `Project.get_task_progress()` tính trung bình tiến độ Task (có weight) và tính Completed/Cancelled là 100; `Project.update_costing()` lấy Timesheet đã submit; `ProjectCostQueries` phân biệt non-stock purchase và stock consumed. Đây là native progress/costing, nhưng không thấy baseline có version, PV/EV theo work package, reporting-period snapshot hay reconciliation rule trong các đoạn đã xem. **Kết luận kiểm tra:** không map `percent_complete` trực tiếp thành EV hay cộng ba tổng costing thành AC trước Fit-Gap và G3; cần policy dữ liệu, anti-double-counting và phép tính độc lập. Quyết định này thể hiện skill đã được dùng trong một run với source ERPNext thực tế. Đây là kiểm tra tư vấn/read-only, **chưa** là E2E site, acceptance v17 hoặc tính đúng EVM.

## Điều kiện tiên quyết, kiểm tra, hoàn tác

Để chuyển candidate sang registry active: (1) xác nhận license từ chủ nguồn; (2) review `SKILL.md`, supporting files, script và dependency tại SHA đã khóa; (3) đối chiếu API với bản Frappe/ERPNext do G1 chọn; (4) chỉ bind cho agent có issue và quyền phù hợp; (5) chạy bài toán đọc/kiểm thử trên site dev/staging được phép và lưu evidence. Reviewer: lead 1.243 cho routing/source; Frappe Engineer cho API/version; Security Reviewer cho script/quyền; EVM Expert cho skill EVM và G3. G1–G6 thuộc owner chuyên môn, không được tự thông qua từ báo cáo này.

Kiểm tra tài liệu bằng `python3 -c 'import csv; ...'` hoặc mở `skill-inventory.csv`; kiểm tra binding lại bằng `"$MULTICA_CLI_PATH" agent skills list <id> --output json`. T-180 không thay dữ liệu ERPNext, binding hay daemon, nên không có thao tác hoàn tác runtime. Nếu sau này bind sai, owner dùng `multica agent skills` để bỏ đúng ID sau khi kiểm tra issue; nếu tài liệu sai, sửa commit và giữ lịch sử Git. KB `~/.local/share/taskagent-kb/INDEX.md` không đọc được trên runtime này; không lấy tài liệu từ runtime khác.
