Welcome to the arcbox wiki!

AI Agent giờ có “máy ảo riêng” để tự chạy, giúp triển khai AI Agent cực nhanh full toàn trình
ArcBox là runtime container + VM mã nguồn mở được viết hoàn toàn bằng Rust, hướng tới việc thay thế Docker Desktop và OrbStack trên Mac.
Điểm đáng chú ý:
* Chạy Docker container, Kubernetes, Linux VM và macOS VM trên cùng một runtime.
* Tạo microVM sandbox riêng cho AI Agent và code không tin cậy.
* AI Agent có thể tự chạy Claude Code trong sandbox, không cần cấp quyền trực tiếp lên máy thật.
* Boot sandbox cực nhanh, mục tiêu dưới 200ms.
* Hỗ trợ Docker CLI, Compose, BuildKit/Buildx và image amd64 trên Apple Silicon.
* Có snapshot/restore, filesystem sharing, networking và SDK Python/TypeScript.
* Local-first nhưng cùng primitive có thể mở rộng lên cloud/fleet.
* Mã nguồn mở với giấy phép MIT/Apache-2.0.
Điểm đáng chú ý nhất của ArcBox không phải chỉ là “Docker Desktop mã nguồn mở”.
Nó đang hướng tới một lớp hạ tầng mới cho AI Agent: mỗi Agent có thể được cấp một máy tính/sandbox riêng, có kernel, filesystem và network riêng để tự do thực thi công việc mà không ảnh hưởng đến máy chủ.
AI Agent + MicroVM + Container + VM trong một runtime Rust.
Đây là một dự án rất đáng theo dõi nếu tương lai của phần mềm sẽ là những Agent tự chạy code và tự vận hành máy tính.