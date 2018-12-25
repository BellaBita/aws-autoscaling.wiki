# Business Context 

`
package jupitor.batch.job;

import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.util.Map;

import jupitor.batch.model.JobDescriptor;
import jupitor.batch.model.JobResult;

public class DefaultJobExecutor extends AbstractJobExecutor {

	public DefaultJobExecutor(JobDescriptor descriptor, Map<String, Object> params) {
		super(descriptor, params);
		// TODO Auto-generated constructor stub
	}

	@Override
	public JobResult doJob() {
		JobResult result = new JobResult(descriptor);

		try {
			Process oProcess = new ProcessBuilder("cmd", "/c", "dir", "/?").start();
			BufferedReader stdOut = new BufferedReader(new InputStreamReader(oProcess.getInputStream()));
			BufferedReader stdError = new BufferedReader(new InputStreamReader(oProcess.getErrorStream()));
			// "표준 출력"과 "표준 에러 출력"을 출력
			
			String out;
			String err;
			
			StringBuilder outSB = new StringBuilder();
			StringBuilder errSB = new StringBuilder();
			
			while ((out = stdOut.readLine()) != null) {
				outSB.append(out);
			}
			while ((err = stdError.readLine()) != null) {
				errSB.append(err);
			}

			// 외부 프로그램 반환값 출력 (이 부분은 필수가 아님)
			int exitCode = oProcess.exitValue();
			int exitValue = oProcess.exitValue();
			
			result.setMessage(outSB.toString());
			result.setFailMessage(errSB.toString());
			result.setSuccess(true);
			
		} catch (Exception e) {
			e.printStackTrace();
		}

		return result;
	}

}
`