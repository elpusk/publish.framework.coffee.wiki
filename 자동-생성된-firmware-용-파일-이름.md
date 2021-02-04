* 자동으로 생생된 firmware 용 파일은 [[임시 폴더]]에 생성되고
* 생성되는 파일 이름은 "temp_fw_se_" 전치사에 session 번호를 문자열로 변환하여 연결하고, 확장자는 "rom"으로 한다.
* C++ 코드로 표현하면
<pre>
<code>
	static std::wstring get_virtual_path_of_temp_rom_file_of_session(unsigned long n_session)
	{
		std::wstring s_file(L"temp\\temp_fw_se_");
		s_file += std::to_wstring((unsigned long)n_session);
		s_file += L".rom";
		return s_file;
	}
</code>
</pre>