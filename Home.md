![](https://i.imgur.com/Ot7oISs.png)
GPUProfiler was developed to assist in educating users about the system resource requirements when performing their daily work and contrast these results with the resource demands of benchmarks. It is not meant to be an exhaustive tool but rather a small and simple to use tool that does not require manual configuration.

# Presentation
[S6504 - A Data-Driven Methodology for NVIDIA GRID™ vGPU™ Sizing ](http://on-demand.gputechconf.com/gtc/2016/video/S6504.html)

# Features
* Captures basic system information (CPU, memory, BIOS, OS, GPU, frame-buffer, VBIOS, driver version) 
* Collects the following metrics over a user defined period of time and sampling interval

1. CPU utilization
2. System memory utilization
3. GPU utilization (in non-vGPU environments)
4. GPU frame-buffer utilization

* Exports metrics to CSV for further analysis
* Saves system and profile data for later comparison