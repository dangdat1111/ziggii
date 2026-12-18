# Roadmap học Zig

Ghi chú học cho chính mình, xếp theo thứ tự từ trên xuống dưới. Cố gắng học lần lượt, đừng nhảy cóc — mấy phần sau dựa rất nhiều vào phần trước.

---

## Vài điều cần biết trước khi bắt đầu

- **Zig đổi nhanh lắm.** Thời điểm viết file này, Zig đang ở khoảng 0.15-0.17. Cú pháp giữa các bản khác nhau nhiều — nhất là build system, `std.Io`, `std.fs`, cách truyền allocator. **Nên cài đúng một bản Zig và ở lại với nó** cho tới khi học xong, rồi mới nâng cấp. Bắt buộc phải mở [Zig Language Reference](https://ziglang.org/documentation/master/) hoặc `zig std` để tra mỗi khi xem video cũ.
- **Zig SHOWTIME không phải nơi để học từ đầu.** Kênh này là nơi Zig Software Foundation đăng talks, live stream giới thiệu dự án. Video hay, nhiều cảm hứng, nhưng không ai dạy bạn từ số 0 cả. Cho nên dùng nó như "món ăn phụ" sau khi học xong mỗi phần, chứ đừng kỳ vọng xem là hiểu ngôn ngữ. Tôi ghi chú sẵn video nào xem ở ngay giai đoạn nào bên dưới.
- Học chính sẽ là: mấy playlist tutorial ghi chú ở dưới, [zig.guide](https://zig.guide), [ziglings](https://github.com/ratfactor/ziglings) (bài tập nhỏ từng bước, làm kèm rất hiệu quả), và docs chính thức.

Cấu trúc roadmap gồm 8 giai đoạn, đánh số từ 0 tới 7. Xong giai đoạn trước rồi mới qua giai đoạn sau.

---

## Tổng quan

```
0 - Cài đặt và thiết lập môi trường
1 - Nền tảng: biến, kiểu dữ liệu, hàm
2 - Điều khiển luồng, struct/enum/union, lỗi, optional
3 - Bộ nhớ: con trỏ, slice, bộ cấp phát (gai đoạn khó nhất)
4 - Comptime, generics, test
5 - Build system, package, module
6 - Standard library, I/O, C interop, WASI
7 - Làm dự án thật + đi sâu theo hướng thích
```

---

## Giai đoạn 0 - Cài đặt và thiết lập

Chạy được `zig version`, `zig init` và `zig build run`, editor có gợi ý code.

- Cài Zig theo hệ điều hành của máy. macOS thì `brew install zig`; Linux dùng snap/apt hoặc tải bản binary trên trang download; Windows dùng zip hoặc scoops/choco.
- Cài **ZLS** (Zig Language Server) cho editor. VSCode, Neovim, Zed đều được.
- `zig init` tạo sẵn một dự án mẫu có `build.zig`, chạy thử `zig build run`.
- Làm quen vài lệnh hay dùng: `zig run`, `zig build`, `zig test`, `zig fmt`.

Video xem theo thứ tự:

1. [Zig in 100 Seconds - Fireship](https://www.youtube.com/watch?v=kxT8-C1vmd4) - chưa tới 3 phút, hiểu sơ Zig là gì.
2. [Beginner's Guide to Zig, Phần 1 - Coding with Tom](https://www.youtube.com/watch?v=ZNypGSqpwdc&list=PL0-BgRHrP_sMpEvPImEbLrLKvx2Swci_6) - phần cài đặt và build đầu tiên.
3. [Zig for Impatient Devs - Isaac Harris-Holt](https://www.youtube.com/watch?v=5I4ZkmMS4-0) - nhìn tổng quan nhanh cả ngôn ngữ.

Làm tới đây là được: `zig version` ra số hiệu, `zig init` rồi `zig build run` in ra "Hello...", vào viết code thấy có autocomplete.

Zig SHOWTIME xem cùng giai đoạn này: [Zig Roadmap 2026](https://www.youtube.com/watch?v=x3hOiOcbgeA) xem để hình dung cộng đồng đi về đâu, không cần gắng hiểu hết đâu.

---

## Giai đoạn 1 - Nền tảng ngôn ngữ

Mục tiêu là viết được chương trình đầu tay: khai báo biến, các kiểu cơ bản, hàm, in ấn.

Học theo thứ tự này:

1. `const` và `var`, suy luận kiểu, `_` để bỏ qua giá trị không dùng.
2. Kiểu số nguyên `u8`...`u128`, `i8`...`i128`, số thực, `usize`. Chú ý khái niệm `comptime_int`.
3. `bool`, `void`, `noreturn`.
4. `@import` và module `std`.
5. `std.debug.print` - lưu ý nó in ra **stderr**, không phải stdout.
6. Hàm: tham số mặc định là `const`, kiểu trả về, kiểu `!void`.
7. Blocks và biểu thức, cú pháp literal `.{ ... }`.
8. Đặt tên và `zig fmt` - viết xong luôn chạy `zig fmt` cho quen.

Video:

1. [Beginner's Guide to Zig, Phần 1 - Coding with Tom](https://www.youtube.com/watch?v=ZNypGSqpwdc&list=PL0-BgRHrP_sMpEvPImEbLrLKvx2Swci_6) - hàm, biến, in ấn.
2. [Beginner's Guide to Zig, Phần 2 - Coding with Tom](https://www.youtube.com/watch?v=N2YD_EuP8wI&list=PL0-BgRHrP_sMpEvPImEbLrLKvx2Swci_6) - slice, `if`, vòng lặp.
3. [Zig in Depth - Dude the Builder](https://www.youtube.com/playlist?list=PLtB7CL7EG7pCw7Xy1SQC53Gl8pI7aDg9t) - playlist dài 50 bài, bắt đầu từ [Installation](https://www.youtube.com/watch?v=MMtvGA1YhW4&list=PLtB7CL7EG7pCw7Xy1SQC53Gl8pI7aDg9t).
4. [How to Actually Learn Zig - tony](https://www.youtube.com/watch?v=dYGSPyp41vY) - kiểu học qua dự án, viết lại lệnh `sort`, xem để biết cách tư duy.

Bài tập: in bảng cửu chương bằng `while`; viết hàm giai thừa đệ quy; thử đoán kiểu của `@sizeOf(u8)` và `@sizeOf(f64)`.

Zig SHOWTIME cùng giai đoạn này:

- [Advanced Hello World in Zig - Loris Cro](https://www.youtube.com/watch?v=iZFXAN8kpPo) - để hiểu câu "Hello World" thực ra chạy những gì.
- [A Look at Zig's Built-ins - Loris Cro](https://www.youtube.com/watch?v=V0sthxzzN3U) - builtin (mấy cái bắt đầu bằng `@`) là gì.

---

## Giai đoạn 2 - Điều khiển luồng và kiểu dữ liệu

Nắm chắc phần này thì code Zig không còn "lạ" nữa.

1. `if`/`else` - ở Zig `if` là một biểu thức, dùng được để gán giá trị.
2. `while` kèm `continue`/`break`, có cả dạng vòng lặp với điều kiện tùy chọn.
3. `for` chạy trên slice và array.
4. `switch` - bắt buộc liệt kê đủ mọi nhánh, không có "default" kiểu C.
5. `struct`, `enum`, `union` kiểu C, và **tagged union** - đây là thứ bạn sẽ dùng nhiều nhất.
6. `optional` (`?T`) - Zig không có null, mọi thứ có thể không có giá trị đều là optional.
7. Lỗi: `error` set, `error union` (`!T`), `try`, `catch`, `defer`.
8. Điểm khó chịu đầu tiên của người mới: không có exception, không có constructor, không có nạp chồng toán tử - "không có điều khiển luồng ẩn". Vừa khó chịu vừa là thế mạnh.

Video:

1. [Zig Tutorial 2026 (Complete Course) - Codynn](https://www.youtube.com/watch?v=b7F4ciVZ7j8) - nhảy theo từng chapter: Control Flow, Optionals, Error Handling, Enums/Tagged Unions/Switch.
2. [Zig Programming Language Beginner's Guide - Coding with Tom](https://www.youtube.com/watch?v=UAS0f42_3uU) - video 3 tiếng có sẵn danh sách chapter, nhảy tới phần Errors, Optionals, Structs/Enums, Tagged Unions.
3. [Zig in Depth - Dude the Builder](https://www.youtube.com/playlist?list=PLtB7CL7EG7pCw7Xy1SQC53Gl8pI7aDg9t) - đọc thêm phần nào thấy chưa rõ.

Bài tập: viết một máy tính kiểu RPN dùng `switch` với tagged union; viết hàm `divide` trả về `!f64` với `error.DivideByZero`; tự parse một cấu trúc JSON đơn giản bằng tagged union (chưa cần thư viện).

Zig SHOWTIME cùng giai đoạn này: [Zigler: Elixir FFIs with Zig](https://www.youtube.com/watch?v=fIxNEILcNGM) - xem để thấy cách người ta xử lý lỗi/optional trong dự án thật. Phần này hơi nâng cao, xem không hiểu hết cũng không sao.

---

## Giai đoạn 3 - Bộ nhớ: con trỏ, slice, bộ cấp phát

Đây là giai đoạn quyết định. Người học bỏ cuộc nhiều nhất là ở đây. Học chậm, viết nhiều ví dụ.

1. Con trỏ: `*T` (một phần tử) và `[*]T` (nhiều phần tử).
2. Con trỏ `const`, con trỏ tới hằng, `&` lấy địa chỉ.
3. **Slice** `[]T` = con trỏ + độ dài. Đây mới là "string" thật sự của Zig.
4. Vì sao Zig không có kiểu string riêng: string chính là `[]const u8`.
5. Stack và heap.
6. **Allocator** - điều làm nên sự khác biệt lớn nhất của Zig so với mọi ngôn ngữ khác:
   - Cái gì cấp phát trên heap đều phải truyền allocator vào: `std.heap.page_allocator`, `GeneralPurposeAllocator`, `ArenaAllocator`, `FixedBufferAllocator`, ...
   - Các hàm đi kèm: `alloc`, `free`, `dupe`, `realloc`.
   - `defer` - cách Zig dọn dẹp bộ nhớ.
7. Lỗi hay gặp: con trỏ trỏ vào vùng nhớ đã pop khỏi stack, slice vượt ra ngoài, double-free. Ở bản Debug build, Zig tự bắt mấy lỗi này giùm.
8. Tư duy vòng đời: dùng `ArenaAllocator` để dọn theo giai đoạn (phase) thay vì theo từng object.

Video:

1. [Zig Tutorial 2026 - Codynn](https://www.youtube.com/watch?v=b7F4ciVZ7j8) - các chapter: Pointers, Allocators, Allocators + ArrayList in Action.
2. [How to Actually Learn Zig - tony](https://www.youtube.com/watch?v=dYGSPyp41vY) - các chapter The Slice Trap, ArrayList, Freeing with defer, dupe.
3. [Zig in Depth - Dude the Builder](https://www.youtube.com/playlist?list=PLtB7CL7EG7pCw7Xy1SQC53Gl8pI7aDg9t) - phần con trỏ/slice/allocator.

Bài tập: viết tay một `ArrayList(u8)` bằng allocator; viết hàm `join(strings: []const []const u8, sep: []const u8, allocator) ![]u8`; thử dùng `ArenaAllocator` trong một vòng xử lý văn bản rồi đo thời gian; cố tình viết code sai rồi build ở chế độ Debug để xem Zig bắt lỗi ra sao.

Zig SHOWTIME **bắt buộc xem** ở giai đoạn này:

- [What's a Memory Allocator Anyway? - Benjamin Feng](https://www.youtube.com/watch?v=vHWiDx_l4V0) - video 91k view, giải thích allocator rõ nhất mà tôi từng xem. Xem ngay sau khi học xong phần allocator.
- [Solving Common Pointer Conundrums - Loris Cro](https://www.youtube.com/watch?v=VgjRyaRTH6E) - các vấn đề con trỏ hay gặp.
- [Reading Zig's Standard Library](https://www.youtube.com/watch?v=NQgju_2mX-8) - tập cách đọc code std lib, cực kỳ hữu ích về sau.

---

## Giai đoạn 4 - Comptime, generics, test

Đây là "siêu năng lực" riêng của Zig, không ngôn ngữ nào làm y hệt.

1. `comptime` - mã chạy lúc biên dịch. Người ta hay nói vui "Zig compile trong lúc compile".
2. `comptime_int`, `comptime_float`.
3. Tham số kiểu `comptime T: type` - cơ chế làm generics.
4. Generic function/struct: `fn List(comptime T: type) type`.
5. `anytype` - nhận bất kỳ kiểu nào lúc comptime.
6. Reflection nhẹ: `@TypeOf`, `@typeInfo`, duyệt field của struct lúc biên dịch.
7. Ôn lại khái niệm "polymorphism không cần class/interface".
8. **Test**: `test "..." {}`, `zig test`, `std.testing.expect`, chạy qua `zig build test`.

Video:

1. [Zig Tutorial 2026 - Codynn](https://www.youtube.com/watch?v=b7F4ciVZ7j8) - các chapter Built-in Testing và Comptime.
2. [Beginner's Guide - Coding with Tom](https://www.youtube.com/watch?v=UAS0f42_3uU) - các chapter Comptime, Generic Linked List, Running code at compile time.
3. [Zig Master - Dude the Builder](https://www.youtube.com/playlist?list=PLtB7CL7EG7pDKdSBA_AlNYrEsISOHBOQL) - playlist 24 bài, đi sâu hơn.

Bài tập: viết `math.Max(comptime T, a, b)` chạy được với cả `u8` lẫn `f64`; tự viết generic `ArrayList`; viết test đầy đủ cho mọi hàm từ giai đoạn 2-3.

Zig SHOWTIME cùng giai đoạn này:

- [Runtime polymorphism: why, how? - Alex Naskos](https://www.youtube.com/watch?v=AHc4x1uXBQE) - giải thích polymophism được làm bằng comptime/generics thế nào.
- [Schedulers and Stuff - kprotty](https://www.youtube.com/watch?v=WRsXxtHGv90) - xem một chương trình generic "nặng đô" vận hành thật.

---

## Giai đoạn 5 - Build system, package, module

Build system của Zig tự nói là sản phẩm hay nhất của mình, nên đáng đầu tư thời gian.

1. `zig init` sinh ra `build.zig`, `build.zig.zon`, `src/root.zig`, `src/main.zig`.
2. Cấu trúc `build.zig`: `standardTargetOptions`, `b.addExecutable`, `b.addLibrary`, `b.addModule`.
3. Các bước (step): `run`, `test`, và tự viết step riêng.
4. `build.zig.zon`: khai báo package và dependency.
5. Phân biệt rõ 3 khái niệm: module, package, dependency.
6. Cross-compile: `zig build -Dtarget=x86_64-windows-gnu` - build cho nền tảng khác không cần cài toolchain riêng. Nghe khó tin nhưng nó làm thật.

Video:

1. [Zig SHOWTIME - Packages, Modules, Dependencies (Build System Basics)](https://www.youtube.com/watch?v=jy7w_7JZYyw) - video mới và rõ nhất về `build.zig`, trùng hợp đúng là của Zig SHOWTIME luôn.
2. [Introduction to Zig Build System - Adebayo](https://www.youtube.com/watch?v=agtZ82VLVkw&list=PLRMNjZSQLv5iGpjubyzlWYcGqiTPVyK3s).
3. Mở `build.zig` và `build.zig.zon` của chính repo này ra đối chiếu từng dòng.

Bài tập: thêm một module `util` vào `build.zig` rồi `@import` từ main; chạy `zig build test` cho toàn bộ test; tự thêm một dependency (gợi ý `zap`, `zig-cli` hoặc Raylib) qua `build.zig.zon`.

Zig SHOWTIME cùng giai đoạn này:

- [zkg: an unofficial package manager - Matt Knight](https://www.youtube.com/watch?v=1yiCgMHDu4k) - nhìn lại giai đoạn trước khi có package manager chính thức.
- [zls: A Zig Language Server](https://www.youtube.com/watch?v=r5fo7k-XIRI) - hiểu công cụ bạn đang dùng hằng ngày.

---

## Giai đoạn 6 - Standard library, I/O, C interop, WASI

Bắt đầu làm việc với thế giới bên ngoài tiến trình.

1. `std.Io` mới: `std.Io.Reader`, `std.Io.Writer`, `std.Io.File`, buffer. Lưu ý API này đổi nhiều qua từng bản.
2. Đọc ghi file: `std.fs`, mở file, đọc stdin, ghi stdout/stderr.
3. `std.mem`: `copy`, `dupe`, `sort`, `trim`, tách chuỗi.
4. Cấu trúc dữ liệu: `std.ArrayList`, `std.StringHashMap`, `std.AutoHashMap`.
5. Network: `std.net` hoặc dùng thư viện bên ngoài như `zap`, `mujo`, `serverz`.
6. **C interop**: `@cImport`, `@cInclude`, link với thư viện C.
7. **WASI/WebAssembly**: `zig build-exe -target wasm32-wasi`, chạy trên wasmtime.
8. Thử chạy cross compile.

Video:

1. [How to Actually Learn Zig - tony](https://www.youtube.com/watch?v=dYGSPyp41vY) - gần như toàn bộ các chapter là std lib thực chiến: Writer/Reader/File/Buffer, ArrayList, `std.mem.sort`.
2. [Zig Programming Language Examples - CodeAndExecute](https://www.youtube.com/playlist?list=PL_1AVI-bgZKTtZ5d0DKRczQ1-ZHudgFO7) - ví dụ HTTP request, và [cách dùng thư viện C trong dự án Zig](https://www.youtube.com/watch?v=JA4bRdm2QXw).
3. [Let's Make a Programming Language in Zig - Coding with Tom](https://www.youtube.com/playlist?list=PL0-BgRHrP_sNg0vYz3KUqTgGua6SYDVJj).
4. [Zig How-to - A Better Corner](https://www.youtube.com/playlist?list=PL6LrLe8aQSRR_1wB5GsLoVwyv5qnAQ_L2) - thao tác file system, parse file ảnh.

Bài tập: viết clone lệnh `cat` bằng `std.Io` (làm theo video của tony thì khỏi suy nghĩ); viết clone `wc` kèm test; viết một HTTP server nhỏ; gọi thử `printf` và `strlen` từ libc bằng `@cImport`; build ra `wasm32-wasi` và chạy bằng wasmtime.

Zig SHOWTIME cùng giai đoạn này:

- [Zig loves WASI! - Jakub Konka](https://www.youtube.com/watch?v=g_Degmqfo4Q) - phần WASM/WASI.
- [Zigler: Elixir FFIs with Zig](https://www.youtube.com/watch?v=fIxNEILcNGM) và [Using Wwise Audio middleware in Zig](https://www.youtube.com/watch?v=gmcmdML-LFc) - C interop trong dự án thật.
- [A tour of std.crypto in Zig](https://www.youtube.com/watch?v=9t6Y7KoCvyk) - video cũ (bản 0.7.0), chỉ nên xem để hiểu khái niệm, đừng học cú pháp trong này.

---

## Giai đoạn 7 - Làm dự án thật

Mục tiêu đơn giản: hoàn thành một dự án để kiến thức "ngấm" thật sự. Chọn một dự án trong bảng dưới, làm xong rồi hẵng làm dự án tiếp.

| Độ khó | Dự án | Video hướng dẫn | Zig SHOWTIME liên quan |
|---|---|---|---|
| Dễ | Clone lệnh `sort`/`cat` | [How to Actually Learn Zig - tony](https://www.youtube.com/watch?v=dYGSPyp41vY) | - |
| Dễ-vừa | Game Space Invaders bằng Raylib | [Learn Zig by building Space Invaders - Code With Cypert](https://www.youtube.com/playlist?list=PLYA3HD4nElQnxWnznih9w0RloSw0hFaYQ) | - |
| Vừa | Interpreter / compiler mini | [Let's Make a Programming Language in Zig - Coding with Tom](https://www.youtube.com/playlist?list=PL0-BgRHrP_sNg0vYz3KUqTgGua6SYDVJj) | [Accelerating the Zig Tokenizer (AVX-512)](https://www.youtube.com/watch?v=E6dWIwPLx3s) |
| Vừa | Raytracer | - | [Raytracing in a Weekend in Zig - Day 1](https://www.youtube.com/watch?v=ZBEYOnfFR90) → [Day 2](https://www.youtube.com/watch?v=wC-VwljMUbo) → [Day 3](https://www.youtube.com/watch?v=BSi-qmhIIvY) |
| Khá | Emulator (CHIP-8 rồi GameBoy) | - | [Zig: a great fit for emulators - Benjamin Feng](https://www.youtube.com/watch?v=jkkUS0nmdsg), [Zig on the PSP](https://www.youtube.com/watch?v=y2qxU10DRSU) |
| Khá | Web server / API | [Let's Learn Zig - Pokelego Dev](https://www.youtube.com/playlist?list=PLOz43BFq3KUHygbvaG8zlS-QNnzHR312q) | [Zig in Production - Jens Goldberg](https://www.youtube.com/watch?v=124wdTckHNY) |

Ngoài ra có một bài tập tuần đáng làm lâu dài: **Advent of Code**. Zig SHOWTIME có playlist giải bài hàng năm, tự code trước rồi mới mở ra xem:

- [Advent of Code 2020 (Zig)](https://www.youtube.com/playlist?list=PL5AY2Vv6EsfQ35qeY1M-kkQXMjbJ1wqbJ)
- [Advent of Code 2021 (Zig)](https://www.youtube.com/playlist?list=PL5AY2Vv6EsfT4e3eBtz6qkE_KI-b-FxwO)
- [Advent of Code 2022 (Zig)](https://www.youtube.com/playlist?list=PL5AY2Vv6EsfTz2AXKqqJ-fSNBr1fKJ6S6)

---

## Thứ tự xem Zig SHOWTIME (bảng tóm tắt)

Nếu chỉ muốn biết bấm video nào của Zig SHOWTIME trước, bảng này xếp theo đúng lộ trình ở trên:

| Thứ tự | Ứng với giai đoạn | Video | Ghi chú |
|---|---|---|---|
| 1 | 0 | [Zig Roadmap 2026](https://www.youtube.com/watch?v=x3hOiOcbgeA) | Xem cho biết bối cảnh |
| 2 | 1 | [Advanced Hello World in Zig](https://www.youtube.com/watch?v=iZFXAN8kpPo) | Hiểu Hello World "thật" |
| 3 | 1 | [A Look at Zig's Built-ins](https://www.youtube.com/watch?v=V0sthxzzN3U) | Builtin là gì |
| 4 | 3 | [What's a Memory Allocator Anyway?](https://www.youtube.com/watch?v=vHWiDx_l4V0) | Allocator, video quan trọng nhất |
| 5 | 3 | [Solving Common Pointer Conundrums](https://www.youtube.com/watch?v=VgjRyaRTH6E) | Con trỏ |
| 6 | 3 | [Reading Zig's Standard Library](https://www.youtube.com/watch?v=NQgju_2mX-8) | Cách đọc std |
| 7 | 4 | [Runtime polymorphism: why, how?](https://www.youtube.com/watch?v=AHc4x1uXBQE) | Comptime/generics |
| 8 | 5 | [Packages, Modules, Dependencies](https://www.youtube.com/watch?v=jy7w_7JZYyw) | Build system |
| 9 | 6 | [Zig loves WASI!](https://www.youtube.com/watch?v=g_Degmqfo4Q) | WASM/WASI |
| 10 | 6 | [Zigler: Elixir FFIs with Zig](https://www.youtube.com/watch?v=fIxNEILcNGM) | C interop |
| 11 | 7 | [Raytracing in a Weekend - Day 1](https://www.youtube.com/watch?v=ZBEYOnfFR90) → [Day 2](https://www.youtube.com/watch?v=wC-VwljMUbo) → [Day 3](https://www.youtube.com/watch?v=BSi-qmhIIvY) | Dự án |
| 12 | 7 | [Zig in Production](https://www.youtube.com/watch?v=124wdTckHNY) | Dự án thật |
| 13 | Nâng cao | [#42 Asynchrony is NOT Concurrency!](https://www.youtube.com/watch?v=l8fDQdSjPQg) | Chỉ khi học async |
| 14 | Nâng cao | [Schedulers and Stuff - kprotty](https://www.youtube.com/watch?v=WRsXxtHGv90) | Chỉ khi học async |
| 15 | Nâng cao | [Zig Compiler Internals - Andrew Kelley](https://www.youtube.com/watch?v=8MbREuiLQrM) | Khi có hứng thú sâu |
| 16 | Nâng cao | [Defeating the Optimizer](https://www.youtube.com/watch?v=kDwdgkCFbrQ) | Khi quan tâm hiệu năng |

Chín dòng đầu có thể xem trong lúc học các giai đoạn tương ứng. Mấy dòng từ 13 trở đi là nâng cao, đợi qua giai đoạn 6 rồi xem cũng chưa muộn.

---

## Sau khi xong 8 giai đoạn - đi sâu theo hướng

Tùy hướng bạn thích mà chọn thêm:

- **Hiệu năng / data-oriented:** [Data Oriented Design for Mortals - Andres Villegas](https://www.youtube.com/watch?v=uI1Yx1CJAB0), [Defeating the Optimizer - Martin Wickham](https://www.youtube.com/watch?v=kDwdgkCFbrQ), [Accelerating the Zig Tokenizer (AVX-512) - Niles Salter](https://www.youtube.com/watch?v=E6dWIwPLx3s), [Real-time Software On Linux](https://www.youtube.com/watch?v=-0D0rFdU6HY).
- **Concurrency / async I/O:** [#42 Asynchrony is NOT Concurrency!](https://www.youtube.com/watch?v=l8fDQdSjPQg), [Discussing the LWN article on Zig Async I/O](https://www.youtube.com/watch?v=JY2Zxu7kngc), [Schedulers and Stuff - kprotty](https://www.youtube.com/watch?v=WRsXxtHGv90).
- **GUI / graphics / game:** [Writing a Wayland Compositor in Zig - Isaac Freund](https://www.youtube.com/watch?v=mwrA5IRGpfU), [Zig SHOWTIME #40 - Orca](https://www.youtube.com/watch?v=X1FeefJdrq4), [Zig SHOWTIME #39 - DVUI](https://www.youtube.com/watch?v=B9dwuBXmTW0), [CrossCraft - Nathan Bourgeois](https://www.youtube.com/watch?v=y40V1Qr3oFM).
- **Compiler / toolchain:** [Zig Compiler Internals - Andrew Kelley](https://www.youtube.com/watch?v=8MbREuiLQrM), [Implementing an ARM backend for stage2 - Joachim Schmidt](https://www.youtube.com/watch?v=qNKGaePky04), [Introduction to MachO linking in Zig - Jakub Konka](https://www.youtube.com/watch?v=eN8abgAF-J4).
- **Hệ thống lớn, nghe cho vui:** [TigerBeetle - A Million Financial Transactions per Second in Zig](https://www.youtube.com/watch?v=BH2jvJ74npM), [How To Avoid Needy Software - Jonathan Marler](https://www.youtube.com/watch?v=4y1B8tFoy-k), [Zig SHOWTIME #38 - Rewriting Roc](https://www.youtube.com/watch?v=WU45hNi_s7Y), [Zig SHOWTIME #37 - μscope](https://www.youtube.com/watch?v=stWBTv6grBc).

---

## Tài liệu để học chính

| Nguồn | Dùng để làm gì |
|---|---|
| [ziglang.org/learn](https://ziglang.org/learn/) | Cổng chính thức, tổng hợp mọi thứ |
| [Zig Language Reference](https://ziglang.org/documentation/master/) | Tra cứu khi cần, mở bên cạnh khi xem video |
| [zig.guide](https://zig.guide) | Đọc song song giai đoạn 1-4 |
| [ziglings](https://github.com/ratfactor/ziglings) | Bài tập nhỏ từng bước, làm kèm từng giai đoạn |
| [learningzig.org](https://learningzig.org) | Playground + bài học tương tác |
| [zig-cookbook](https://github.com/zigcc/zig-cookbook) | Tra công thức nhanh khi cần |
| [Zig by Example](https://zigbyexample.github.io/) | Ví dụ ngắn, xem lướt |

Cách kết hợp cho mỗi giai đoạn (lặp lại đều đặn thì hiệu quả):

1. Đọc phần tương ứng trong [zig.guide](https://zig.guide).
2. Xem video hướng dẫn đã ghi chú ở giai đoạn đó.
3. Làm bài tập của giai đoạn đó.
4. Làm ziglings tới hết phần tương ứng.
5. Xem 1-2 video Zig SHOWTIME đã ghi chú ở giai đoạn đó.

---
Nhớ kỹ điều này: đừng có nhảy cóc. Zig không phải thứ xem lướt qua là biết. Mỗi giai đoạn đều phải gõ code bằng tay thì mới qua cửa ải được. Gud luck ae!
