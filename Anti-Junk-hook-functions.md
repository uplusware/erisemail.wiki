Hook functions:

	void* mfilter_init();

	void mfilter_emaildomain(void* filter, const char* domain, unsigned int len);

	void mfilter_clientip(void* filter, const char* ip, unsigned int len);

	void mfilter_clientdomain(void * filter, const char* domain, unsigned int len);

	void mfilter_mailfrom(void * filter, const char* from, unsigned int len);

	void mfilter_rcptto(void * filter, const char* to, unsigned int len);

	void mfilter_data(void * filter, const char* buffer, unsigned int len);

	void mfilter_result(void * filter, int* isjunk);

	void mfilter_exit(void * filter);

MailFilter struct:

	typedef struct
        {
        	int isJunk;
	        int isVirs;
        	FILE * fLog;
        	sem_t* semLog;
        } MailFilter;
