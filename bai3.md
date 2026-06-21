Prompt:

"Mã này bị lỗi gì?"

là một prompt quá ngắn và thiếu ngữ cảnh nên AI dễ bỏ sót lỗi logic vì:

Đoạn code không có lỗi cú pháp (Syntax Error).
Chương trình biên dịch và chạy bình thường.
Không xuất hiện Exception hoặc Stack Trace.
AI có thể chỉ kiểm tra cú pháp thay vì phân tích hành vi thực tế của thuật toán.
Không có ca kiểm thử cụ thể để chứng minh kết quả sai.

Ví dụ với mảng {1, 2, 3, 4}:

Không có phần tử trùng lặp.
Nhưng vòng lặp trong bắt đầu bằng j = i.
Ngay lần đầu tiên: arr[0] == arr[0] luôn đúng.
Hàm trả về 1 mặc dù mảng không có phần tử trùng.

Do đó nếu không cung cấp dữ liệu kiểm thử và yêu cầu phân tích logic, AI có thể kết luận sai rằng chương trình hoạt động bình thường.

Nội dung Prompt tối ưu mới

Hãy đóng vai trò là một Code Auditor chuyên kiểm tra lỗi logic trong Java.

Bối cảnh: Tôi nghi ngờ hàm tìm phần tử trùng lặp đầu tiên dưới đây có lỗi logic mặc dù chương trình biên dịch và chạy bình thường.

Mã nguồn:

public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {

        for (int i = 0; i < arr.length; i++) {

            for (int j = i; j < arr.length; j++) {

                if (arr[i] == arr[j]) {

                    return arr[i];

                }

            }

        }

        return null;

    }

}

Ca kiểm thử:

int[] arr = {1, 2, 3, 4};

Kết quả mong đợi: null (không có phần tử trùng lặp)

Kết quả thực tế: 1

Yêu cầu:

Phân tích chi tiết nguyên nhân gốc rễ của lỗi logic.
Giải thích tại sao vòng lặp hiện tại cho kết quả sai.
Đánh giá độ phức tạp thời gian của thuật toán hiện tại.
Viết lại thuật toán sử dụng HashSet để giảm độ phức tạp từ O(N²) xuống O(N).
Trả về mã nguồn Java hoàn chỉnh sau khi sửa và giải thích ngắn gọn bằng tiếng Việt.
Mã nguồn Java đã sửa sử dụng HashSet
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {

        Set<Integer> seen = new HashSet<>();

        for (int num : arr) {
            if (seen.contains(num)) {
                return num;
            }
            seen.add(num);
        }

        return null;
    }

    public static void main(String[] args) {
        int[] arr1 = {1, 2, 3, 4};
        int[] arr2 = {1, 2, 3, 2, 5};

        System.out.println(findDuplicate(arr1)); // null
        System.out.println(findDuplicate(arr2)); // 2
    }
}

Giải thích ngắn gọn:

Thuật toán cũ có độ phức tạp O(N²) do sử dụng hai vòng lặp lồng nhau.
Lỗi xảy ra vì j bắt đầu từ i, khiến phần tử luôn được so sánh với chính nó (arr[i] == arr[i] luôn đúng).
Thuật toán mới dùng HashSet để lưu các phần tử đã gặp.
Nếu một phần tử đã tồn tại trong HashSet thì đó là phần tử trùng lặp đầu tiên.
Độ phức tạp giảm xuống còn O(N) và mã nguồn dễ đọc hơn.