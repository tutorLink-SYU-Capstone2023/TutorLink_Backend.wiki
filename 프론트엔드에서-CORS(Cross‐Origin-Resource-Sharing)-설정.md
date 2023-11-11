CORS 설정 추가:

백엔드(서버)에서 CORS를 허용하도록 설정합니다.
Spring Boot에서는 @CrossOrigin 어노테이션을 사용하여 특정 컨트롤러 또는 메서드에 대한 CORS를 설정할 수 있습니다.

@RestController
@RequestMapping("/api/universities")
public class UniversityController {

    @Autowired
    private UniversityRepository universityRepository;

    @GetMapping("/list")
    @CrossOrigin(origins = "http://localhost:프론트엔드포트") // 프론트엔드 포트로 수정
    public List<University> getUniversityList() {
        return universityRepository.findAll();
    }
}

