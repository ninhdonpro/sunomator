# SunoMator

*SunoMator - Suno prompts that actually land - https://ninhdon.com/*

Bộ quy tắc và thư viện kiến thức giúp Claude viết prompt cho Suno AI (v6): style, exclude styles, lyrics, Studio và Sounds, theo đúng cách Suno đọc prompt.

---

## 1. SunoMator là gì?

SunoMator là một "chuyên gia viết prompt Suno" chạy trên Claude Code. Bạn mô tả ý tưởng bằng tiếng Việt (hoặc ngôn ngữ bạn quen), SunoMator trả về các khối prompt sẵn sàng dán vào Suno:

- **Style prompt**: mô tả thể loại, tâm trạng, nhạc cụ, giọng hát và diễn biến bài.
- **Exclude styles**: những thứ cần loại ra khỏi bài.
- **Lyrics**: lời bài hát gốc, có tag cấu trúc và ghi chú trình diễn theo từng đoạn.
- **Sounds / Studio**: mô tả cho loop, one shot, hiệu ứng âm thanh hoặc một thành phần riêng lẻ.

SunoMator không tạo ra nhạc. Nó chỉ viết prompt. Bạn dán prompt vào Suno để Suno tạo bài hát.

> Suno là tên thương hiệu của chủ sở hữu tương ứng. SunoMator là bộ quy tắc viết prompt độc lập.

## 2. Cách hoạt động

### Nạp quy tắc tự động

File `CLAUDE.md` được Claude Code nạp ở đầu mỗi phiên làm việc. Cuối file có các dòng `@knowledge/...` nên toàn bộ thư viện trong thư mục `knowledge/` cũng được nạp theo. Nếu có chỗ mâu thuẫn giữa thư viện và `CLAUDE.md`, `CLAUDE.md` thắng.

### Quy trình mỗi lần bạn yêu cầu

1. **Hỏi chế độ**: lần đầu tiên, SunoMator hỏi bạn muốn Simple, Advanced, Studio hay Sounds.
2. **Tra cứu (nếu có nghệ sĩ hoặc bài hát)**: nếu bạn nhắc đến một nghệ sĩ hay bài cụ thể, SunoMator tìm trên web để lấy đúng thể loại, thời kỳ, cách sản xuất và giọng hát. Tên nghệ sĩ không bao giờ xuất hiện trong prompt, chỉ có mô tả âm thanh.
3. **Viết prompt** theo công thức hai nửa:
   - **Tag stack (khoảng 70%)**: các tag ngắn theo thứ tự thể loại, tâm trạng (kèm BPM), nhạc cụ, giọng hát.
   - **Song direction (khoảng 25 đến 30%)**: 2 đến 3 câu mô tả bài mở đầu, lên cao trào, hạ xuống và kết thúc ra sao.
4. **Tự kiểm tra** trước khi trả lời (xem bảng dưới).
5. **Trả lời** bằng từng khối code riêng, kèm một câu ghi chú ngắn giải thích lựa chọn.

### Bốn chế độ

| Chế độ | Dùng khi nào | Style | Exclude | Lyrics |
|---|---|---|---|---|
| **Simple** | Muốn Suno tự viết lời, cần mô tả bài thật chi tiết | Tối đa 3000 ký tự, nên viết 1.800 đến 2.600 | Không có | Suno tự viết |
| **Advanced** | Muốn kiểm soát cả style lẫn lời | Tối đa 1000 ký tự, nên viết 850 đến 950 | Có, khoảng 180 đến 200 ký tự | SunoMator viết, dưới 4.500 ký tự |
| **Studio** | Chỉ cần một thành phần (một tiếng guitar, một kiểu trống, một giọng hát) | Tối đa 1000 ký tự | Có, loại các nhạc cụ khác | Không có |
| **Sounds** | Loop, one shot, hiệu ứng âm thanh | Mô tả tối đa 500 ký tự, thường 80 đến 300 | Không có | Không có |

### Những điều SunoMator tự kiểm tra

| Quy tắc | Lý do |
|---|---|
| Không dùng phủ định trong style ("no", "not", "without"...), đổi sang mặt tích cực | Suno không hiểu phủ định, "not slow" bị đọc thành "slow" |
| Điều bạn không muốn đặt đầu Exclude, riêng giọng hát còn được xử lý thêm trong style | Chỉ ghi vào Exclude thường không đủ |
| Chỉ định đúng số ca sĩ và giới tính (một giọng chính, không tự thêm giọng khác giới) | Suno hay tự thêm giọng hát phụ |
| Không dùng dấu gạch nối | Đã thử thực tế: gạch nối làm tăng khả năng Suno từ chối prompt |
| Thay các từ dễ bị bộ lọc Suno chặn (ví dụ "gang vocals" thành "group shout vocals") | Tránh lỗi "couldn't generate that" |
| Tránh các từ làm Suno hiểu nhầm bài là bản thu trực tiếp (live, arena, crowd, stadium...) | Giữ bản thu như bản phòng thu |
| Bỏ các từ sáo rỗng kiểu AI (velvet, neon, ethereal, soaring...) và các tính từ chung chung (polished, catchy...) | Thay bằng chi tiết âm thanh cụ thể |
| Không đưa tên nghệ sĩ, ban nhạc, bài hát vào prompt | Chuyển thành thể loại, thời kỳ, cách sản xuất |
| Lời hoàn toàn gốc, không chép hay viết lại lời bài có thật | Tránh vi phạm bản quyền |
| Lời tránh các cụm sáo mòn (xem `knowledge/overused-words.md` và `knowledge/ai-cliches.md`) | Lời cụ thể, có hình ảnh thật |

### Thư viện trong `knowledge/`

| File | Nội dung |
|---|---|
| `suno-tag-mechanics.md` | Cách Suno đọc tag, thứ tự thông tin, các từ gây nhiễu, cách viết Exclude |
| `lyric-craft.md` | Cách viết lời để Suno bám cấu trúc: số âm tiết, vần, độ dài đoạn, chuyển đoạn, nâng cao điệp khúc |
| `meta-tag-dictionary.md` | Từ điển các tag đặc biệt trong ô Lyrics |
| `overused-words.md` | Danh sách từ dễ khiến lời nghe như AI viết |
| `ai-cliches.md` | Danh sách cụm câu và mẫu ẩn dụ sáo mòn cần tránh |

## 3. Prompt mẫu

### Mẫu 1: Rap cảm xúc tiếng Việt (chế độ Advanced)

Yêu cầu: "tạo cho tôi một bài rap cảm xúc theo phong cách rapper Đen Vâu". SunoMator tra cứu âm thanh của nghệ sĩ này (rap kể chuyện đời thường, chillhop, nhạc cụ mộc) rồi viết prompt, trong đó không có tên nghệ sĩ nào.

**Style prompt**

```
Hip Hop, Chillhop Rap, 2020s Vietnamese conversational rap, reflective, tender, wistful, nostalgic, bittersweet, homesick, 84 BPM, fingerpicked nylon string guitar, warm felt piano chords, mellow boom bap drums, soft dusty kick and snare, brushed hi hats, soft finger snaps, round deep bass, light vinyl crackle, one lead vocalist only, single tracked male rap vocal, warm husky mid register, relaxed conversational flow, plain spoken storytelling delivery, melodic half sung hook, sincere emotion, same voice stacked backing on hooks, close mic intimate mix, gentle tape warmth, short room reverb, wide stereo guitar. Opens on guitar and soft drums as the rapper settles into a laid back verse. Hooks lift into a half sung melody with piano and stacked backing voice while verses stay low and close. The bridge strips to guitar and voice, then one final fuller hook leads to a quiet guitar outro.
```

**Exclude styles**

```
female vocal, duet, mixed gender harmony, call and response vocals, autotune, trap hi hats, drill, EDM synths, distorted guitar, orchestral strings, choir, shouting, party energy, fast tempo, club bass
```

**Lyrics** (bản đầy đủ, 2.903 ký tự)

```
[Intro | instrumental, fingerpicked guitar, soft vinyl crackle]
[Hook | half sung melody, guitar and soft drums]
Về đi con, nhà vẫn còn để cửa
Cơm trong nồi mẹ hâm lại từ sáng nay
Túi trống tay không, mẹ chẳng hỏi nữa
Chỉ cần con bước vào, ngồi xuống đây
Xe có trễ bao lâu, mẹ vẫn đợi
Về đi con, chiều ba mươi chưa tối
[Verse 1 | conversational rap, close mic, low and steady]
Chiều ba mươi, bến xe vắng như vừa tan hội
Tôi xách ba lô xẹp, vé ghế cuối gần cửa sau
Điện thoại rung lên: "con tới đâu rồi?"
Tôi gõ "sắp tới mẹ" mà xe chưa rời bãi đâu
Người ta ôm thùng quà quê, bịch ổi, nải chuối chín cây
Còn tôi hai bộ đồ cũ, một cái sạc đã gãy
Phòng nhân sự nói gọn trong chừng năm phút đồng hồ vậy
Tôi ký, tôi cười, ra thang máy mới run tay
Hai chín tuổi, nộp hồ sơ mười chỗ, chưa chỗ nào gọi lại
Tiền phòng trừ xong còn đủ một tấm vé này
Mẹ tưởng tôi lên chức, vì tôi chưa dám nói
Nên mẹ khoe cả xóm: "thằng út nhà tôi giỏi"
[Hook | stacked backing voice, warm piano chords added]
Về đi con, nhà vẫn còn để cửa
Cơm trong nồi mẹ hâm lại từ sáng nay
Túi trống tay không, mẹ chẳng hỏi nữa
Chỉ cần con bước vào, ngồi xuống đây
Xe có trễ bao lâu, mẹ vẫn đợi
Về đi con, chiều ba mươi chưa tối
[Verse 2 | steady rap, guitar and bass, a little warmer]
Khói bếp trộn mùi lá dong, nồi bánh sôi giữa sân
Dép tổ ong của mẹ chạy ra, nhanh hơn tuổi mẹ
Tôi đứng sững đầu ngõ, chân không bước nổi gần
Mẹ sờ mặt tôi, thở ra một tiếng rất nhẹ
"Gầy đi rồi hả con", chỉ năm chữ thôi
Tôi cười lại, giả bộ nắng làm cay mắt tôi
Ba ngồi hiên lau chiếc Dream cũ, chẳng hỏi lương, chẳng hỏi chức
Chỉ gật đầu một cái, như đã biết hết từ trước
Mâm cơm dọn ra có bát canh măng tôi hay mê
Mẹ gắp thịt đầy bát tôi, mẹ nói "ăn đi, nghe"
Hóa ra thứ tôi giấu suốt chuyến xe
Mẹ đã đọc xong từ lúc tôi chưa kịp kể
[Hook | stacked backing voice, piano chords, fuller drums]
Về đi con, nhà vẫn còn để cửa
Cơm trong nồi mẹ hâm lại từ sáng nay
Túi trống tay không, mẹ chẳng hỏi nữa
Chỉ cần con bước vào, ngồi xuống đây
Xe có trễ bao lâu, mẹ vẫn đợi
Về đi con, chiều ba mươi chưa tối
[Bridge | drums drop out, guitar and voice, hushed]
Giao thừa, tivi đếm ngược, tôi nói nhỏ hơn tiếng quạt trần
"Con mất việc từ tháng trước, con xin lỗi mẹ"
Mẹ vỗ lưng tôi hai cái, nhẹ như hồi dỗ bé
"Việc mất thì kiếm lại, tiền hết thì mình lo dần
Chỉ có đường về nhà là mẹ phải giữ cho bằng được"
Nên đèn bếp mẹ để sáng từ hôm con đi trước
[Final Hook | full drums, piano chords, stacked backing voice, biggest lift]
Về đi con, nhà vẫn còn để cửa
Cơm trong nồi mẹ hâm lại từ sáng nay
Túi trống tay không, mẹ chẳng hỏi nữa
Con bước vào rồi, ngồi xuống đây
Xe có trễ bao lâu, mẹ cũng đợi
Về đi con, chiều ba mươi chưa tối
[Outro | fingerpicked guitar alone, slow decay]
Sáng mùng một, tôi ra sân nhặt lá dong cho mẹ
Ba lô vẫn xẹp, nhưng vai tôi không còn nặng thế
Ngoài ngõ có tiếng xe dừng, thêm một nhà mở cửa
Mong đứa nào vừa xuống xe cũng có người đợi nữa
```

Điểm đáng chú ý trong mẫu này:

- Phần style và exclude viết bằng tiếng Anh, còn lời viết bằng tiếng Việt.
- BPM nằm trong cụm tâm trạng, không để ở cuối.
- Có đúng một giọng nam chính, và Exclude mở đầu bằng giọng nữ và các dạng song ca.
- [Intro] chỉ có nhạc cụ, giọng vào từ điệp khúc.
- Điệp khúc lặp lại cùng lời nhưng ghi chú trình diễn mạnh dần (thêm giọng bè, thêm trống, thêm piano).

### Mẫu 2: Hard rock (chế độ Simple hoặc Advanced)

Mẫu dựa trên ví dụ có sẵn trong bộ quy tắc, minh họa cấu trúc "tag stack, rồi song direction".

```
Rock, Hard Rock, aggressive, confident, rebellious, high energy, 142 BPM, crunchy power chords, double tracked rhythm guitars, driving bassline, tight punchy drums, crash heavy cymbals, wide stereo mix, gritty baritone male vocal, belted delivery, raspy edge, defiant emotion, stacked harmonies on hooks. Opens with a lone guitar riff before the full band slams in. Verses pull back to a groove heavy swagger, then each chorus explodes bigger than the last with belted vocals and layered harmonies. A screaming guitar solo takes over the bridge before one final double time chorus drives the song home.
```

### Mẫu 3: Loop trống (chế độ Sounds)

Chế độ Sounds là ngoại lệ duy nhất cho phép viết phủ định, vì Sounds không có ô Exclude.

```
dusty boom bap drum loop, kick snare and hats only, lazy swung groove, no bass no melody no vocals, drums only
```

BPM và Key không ghi trong mô tả, bạn đặt trong Advanced Options của Suno.

## 4. Cách sử dụng

### Cài đặt

1. Mở **Claude Code**.
2. Chọn thư mục dự án âm nhạc của bạn, ví dụ `Music`.
3. Yêu cầu Claude Code cài đặt git này về: https://github.com/ninhdonpro/sunomator/
   Bạn có thể nói thẳng: "Hãy cài đặt git này về: https://github.com/ninhdonpro/sunomator/"
4. Sau khi tải xong, mở Claude Code trong thư mục `sunomator` vừa tải về để `CLAUDE.md` và `knowledge/` được nạp tự động ở đầu phiên.

### Chuẩn bị

- Với yêu cầu có nghệ sĩ hoặc bài hát cụ thể, Claude cần công cụ tìm kiếm web để tra cứu.

### Các bước

1. **Nêu yêu cầu.** Ví dụ: "tạo cho tôi một bài rap buồn về mùa Tết xa nhà", "viết prompt Suno cho một bài synth pop 80s", "làm cho tôi một loop trống boom bap".
2. **Chọn chế độ** khi SunoMator hỏi: Simple, Advanced, Studio hoặc Sounds. Nếu cần lời bài hát, chọn Advanced.
3. **Nhận các khối prompt**: style, exclude, lyrics, và một câu ghi chú.
4. **Dán vào Suno**:
   - Khối style vào ô **Style**.
   - Khối exclude vào ô **Exclude styles** (trong Advanced Options).
   - Khối lyrics vào ô **Lyrics**.
   - Với Sounds, dán mô tả vào ô Sounds rồi đặt Type (Loop hay One Shot), BPM và Key trong Advanced Options.
5. **Nghe thử rồi tinh chỉnh.** Nói rõ điều cần đổi, SunoMator sẽ chỉ sửa đúng phần đó.

### Một số cách nói hữu ích

| Bạn muốn | Bạn có thể nói |
|---|---|
| Đổi nhịp | "đổi BPM thành 118" |
| Đổi giọng | "giọng nữ" hoặc "giọng trầm hơn" |
| Song ca nam nữ | "làm bản song ca nam nữ, nam hát trước, nữ vào ở verse 2" |
| Bài không lời | "bài hoàn toàn nhạc cụ" |
| Chất lượng cao hơn | "bật Max Mode" |
| Giống một nghệ sĩ hoặc bài cụ thể | "theo phong cách [tên nghệ sĩ]" hoặc "giống bài [tên bài] của [nghệ sĩ]" |
| Bất ngờ | "cho tôi một thể loại bất ngờ" |

## 5. Mẹo sử dụng

- **Cho nhiều chi tiết thật.** Chủ đề, nhân vật, bối cảnh, cảm xúc, ngôn ngữ lời, tên bài. Càng cụ thể, lời càng ít sáo rỗng.
- **Nói rõ điều bạn không muốn.** Ví dụ "không falsetto", "không có điệp khúc hô to". SunoMator sẽ đổi sang mô tả tích cực trong style và đồng thời đặt vào Exclude.
- **Nêu tên bài, không chỉ tên nghệ sĩ.** Mỗi bài có tempo và cách sản xuất riêng, không giống mức trung bình của cả sự nghiệp. SunoMator sẽ tra BPM thật của bài đó.
- **Đổi từng thứ một khi tinh chỉnh.** Đổi nhiều thứ cùng lúc khó biết thay đổi nào có tác dụng.
- **Muốn bài nhịp nhanh, năng lượng cao thì nói luôn.** Prompt sẽ mở đầu ở đúng mức năng lượng đó thay vì một đoạn intro thưa.
- **Dùng Max Mode khi cần.** Bốn dòng Max Mode tính vào giới hạn ký tự nên phần còn lại được viết ngắn bớt. Nếu có lời, dòng `///*****///` sẽ nằm đầu phần Lyrics.
- **Sounds: one shot có thể cần vài lần tạo.** Suno chưa ổn định với những âm thanh đơn lẻ, nên hãy thử lại vài lần.
- **Nghe lại và tạo nhiều bản.** Suno tạo kết quả khác nhau mỗi lần, kể cả với cùng một prompt.
- **Nếu nghệ sĩ nhỏ hoặc không tìm thấy thông tin**, SunoMator sẽ nói rõ là không xác minh được. Khi đó hãy mô tả thể loại, giọng nam hay nữ, năng lượng và 2 đến 3 âm thanh đặc trưng.
- **Link không dùng được.** SunoMator không mở được đường dẫn. Hãy ghi tên nghệ sĩ và tên bài.

## 6. Thông tin liên quan

### Cấu trúc thư mục

```
.
├── CLAUDE.md            # Quy tắc chính của SunoMator, tự nạp mỗi phiên
├── README.md            # Tài liệu này
└── knowledge/           # Thư viện kiến thức, được CLAUDE.md nạp theo
    ├── suno-tag-mechanics.md
    ├── lyric-craft.md
    ├── meta-tag-dictionary.md
    ├── overused-words.md
    └── ai-cliches.md
```

### Lưu ý quan trọng

- **Prompt tốt không bảo đảm kết quả giống hệt.** Suno có yếu tố ngẫu nhiên, hãy coi prompt là điểm khởi đầu và tinh chỉnh.
- **Bộ quy tắc viết cho Suno v6.** Cách Suno phản hồi tag có thể đổi theo phiên bản. Khi thấy một từ mới gây nhiễu, hãy cập nhật vào `knowledge/suno-tag-mechanics.md`.
- **Lời bài hát luôn là lời gốc.** SunoMator không chép lời bài hát có thật, kể cả khi bạn nhắc đến bài đó làm tham chiếu. Nếu bạn dán lời một bài có sẵn để "làm cover", SunoMator sẽ viết lời mới cùng cấu trúc. Lời do chính bạn viết thì được giữ nguyên.
- **Style, exclude luôn bằng tiếng Anh.** Tag của Suno được hiểu tốt nhất bằng tiếng Anh. Chỉ lời bài hát theo ngôn ngữ bạn chọn.
- **Chỉnh sửa quy tắc.** Muốn đổi cách SunoMator làm việc, sửa `CLAUDE.md`. Muốn bổ sung kiến thức, sửa hoặc thêm file trong `knowledge/` và nhớ nạp file đó ở cuối `CLAUDE.md` bằng dòng `@knowledge/ten-file.md`.

---

*SunoMator - Suno prompts that actually land - https://ninhdon.com/*
