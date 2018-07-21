This server is extensible into many hot-plug server applications (modules).
Itself server has no high level logic. 

*put an example there*

Here are the main methods which you can use in your application:
`
    
    using namespace Neko::Skylar; // the server
    using namespace Neko::Net; // lower level utilities

    extern "C"
    { 
        /** This is called on early module initialization. */
        bool OnApplicationInit(ApplicationInitContext context)
        { 
            // context contains some useful shared server objects which this application can use (e.g. file system, allocator)
        }
    
        /** This is called when a requested application has been found. */
        int16 OnApplicationRequest(RequestData* request, ResponseData * response)
        { }
    
        /** Called when request has finished. */
        void OnApplicationPostRequest(ResponseData * response)
        { }
    
        void OnApplicationExit()
        { };
    }`