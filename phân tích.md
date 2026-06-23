1. Phân tích lỗ hổng mã nguồn ban đầu

Ví dụ trình bày:

1. Thiếu Validation dữ liệu đầu vào
- Không kiểm tra tài khoản nguồn có tồn tại hay không.
- Không kiểm tra tài khoản đích có tồn tại hay không.
- Không kiểm tra số tiền chuyển > 0.
- Không kiểm tra số dư tài khoản nguồn.

2. Thiếu Transaction
- Nếu save(from) thành công nhưng save(to) thất bại sẽ gây mất tiền.
- Vi phạm tính Atomicity của ACID.

3. Thiếu Exception Handling
- Dễ phát sinh NullPointerException.
- Không có Custom Exception phục vụ nghiệp vụ.

4. Thiếu Logging
- Không thể audit giao dịch.
- Khó truy vết lỗi trong Production.

5. Sử dụng double cho tiền tệ
- Có thể gây sai số làm tròn.
- Nên sử dụng BigDecimal.
2. Trình bày 3 Prompt cải tiến
   Prompt vòng 1 (Robustness)
   Bạn là Senior Java Backend Developer.

Hãy refactor đoạn code chuyển tiền sau:

Yêu cầu:
- Kiểm tra tài khoản nguồn tồn tại.
- Kiểm tra tài khoản đích tồn tại.
- Kiểm tra amount > 0.
- Kiểm tra số dư đủ để chuyển.
- Sử dụng BigDecimal.
- Tạo Custom Exception:
    + AccountNotFoundException
    + InvalidAmountException
    + InsufficientBalanceException

Chỉ tập trung vào Robustness.
Prompt vòng 2 (Maintainability)
Tiếp tục cải tiến phiên bản trước.

Yêu cầu:
- Sử dụng @Service.
- Constructor Injection bằng Lombok @RequiredArgsConstructor.
- Thêm @Transactional.
- Thêm @Slf4j.
- Log giao dịch bắt đầu, thành công, thất bại.
- Đảm bảo rollback khi xảy ra Exception.
  Prompt vòng 3 (Context-specific Tuning)
  Tiếp tục cải tiến phiên bản hiện tại.

Yêu cầu:
- Trả về TransactionResult.
- Sử dụng Java Record.
- Viết JUnit 5 + Mockito.
- Test trường hợp không đủ số dư.
- Verify repository.save() không được gọi.
3. Code cuối cùng

Trong phần code cuối cùng nên có:

TransactionResult
public record TransactionResult(
String transactionId,
String status,
String message,
BigDecimal amount,
LocalDateTime timestamp
) {}
Custom Exceptions
public class AccountNotFoundException extends RuntimeException {
public AccountNotFoundException(Long accountId) {
super("Account not found: " + accountId);
}
}
public class InvalidAmountException extends RuntimeException {
public InvalidAmountException() {
super("Amount must be greater than zero");
}
}
public class InsufficientBalanceException extends RuntimeException {
public InsufficientBalanceException() {
super("Insufficient balance");
}
}
AccountService
@Service
@RequiredArgsConstructor
@Slf4j
public class AccountService {

    private final AccountRepository accountRepository;

    @Transactional
    public TransactionResult transfer(
            Long fromAccountId,
            Long toAccountId,
            BigDecimal amount) {

        if (amount == null || amount.compareTo(BigDecimal.ZERO) <= 0) {
            throw new InvalidAmountException();
        }

        Account from = accountRepository.findById(fromAccountId)
                .orElseThrow(() ->
                        new AccountNotFoundException(fromAccountId));

        Account to = accountRepository.findById(toAccountId)
                .orElseThrow(() ->
                        new AccountNotFoundException(toAccountId));

        if (from.getBalance().compareTo(amount) < 0) {
            throw new InsufficientBalanceException();
        }

        from.setBalance(from.getBalance().subtract(amount));
        to.setBalance(to.getBalance().add(amount));

        accountRepository.save(from);
        accountRepository.save(to);

        return new TransactionResult(
                UUID.randomUUID().toString(),
                "SUCCESS",
                "Transfer completed successfully",
                amount,
                LocalDateTime.now()
        );
    }
}
JUnit Test
@ExtendWith(MockitoExtension.class)
class AccountServiceTest {

    @Mock
    private AccountRepository accountRepository;

    @InjectMocks
    private AccountService accountService;

    @Test
    void shouldThrowExceptionWhenBalanceNotEnough() {

        Account from = new Account();
        from.setBalance(new BigDecimal("1000"));

        Account to = new Account();
        to.setBalance(new BigDecimal("500"));

        when(accountRepository.findById(1L))
                .thenReturn(Optional.of(from));

        when(accountRepository.findById(2L))
                .thenReturn(Optional.of(to));

        assertThrows(
                InsufficientBalanceException.class,
                () -> accountService.transfer(
                        1L,
                        2L,
                        new BigDecimal("5000"))
        );

        verify(accountRepository, never()).save(any());
    }
}